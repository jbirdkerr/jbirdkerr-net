---
title: "vramble: Watching My GPU Without watch nvidia-smi"
description: A single Rust binary that reads NVIDIA GPU telemetry and shows it as a terminal dashboard, serves it to Prometheus, or records it to SQLite, all testable on a machine with no GPU.
pubDate: 2026-12-01
tags: [rust, gpu, nvidia, prometheus, observability, wsl2]
draft: false
---

## Why I built this

My desktop has one NVIDIA card, an RTX 5060 Ti, and it spends a good part of the day running local inference and the odd CUDA experiment. For a long time my monitoring was a terminal tab with `watch nvidia-smi` in it. That works, but it shows one moment at a time, nothing is kept, and it can't tell me when the card has been sitting at 85°C for ten minutes while I'm in another window.

The other end of the scale is NVIDIA's DCGM exporter plus Prometheus plus Grafana. That's the right answer for a rack of GPUs, and far too much for one card under my desk.

So I built something in between. **vramble** is one Rust binary that reads GPU telemetry through NVML, NVIDIA's management library, and does three things with it:

- a **live terminal dashboard**,
- a **Prometheus exporter** for when I do want graphs,
- a **SQLite recorder** with a `query` command and threshold alerts, for when I don't.

The code is at [jbirdkerr/vramble](https://github.com/jbirdkerr/vramble), dual-licensed MIT or Apache-2.0.

![The vramble dashboard showing two GPU panels with usage bars and sparklines for utilization, VRAM, temperature and power, a process table, and the help popup.](../../assets/blog/vramble/01-dashboard.gif)

That recording runs against vramble's built-in mock backend, which is why it shows two GPUs and one of them is power-capped. On my real card under a CUDA load, it looks like this:

```text
 vramble  host: jk-desktop  driver 610.74  CUDA 13.3                       22:32:05  1s
┌ GPU 0  NVIDIA GeForce RTX 5060 Ti ───────────────────────────────────────────────────┐
│Util  ████████████████████   99%             ▁████████████████████▇█████████████ util │
│VRAM  ██████░░░░░░░░░░░░░░  2.5 / 8.0 GiB    ▂▃▃▃▃▃▃▃▃▃▃▃▃▃▃▃▃▃▃▃▃▂▃▃▃▃▃▃▃▃▃▃▃▃▃ vram │
│Temp  64°C   Power 121 / 180 W   Fan 34%     ▄▅▅▅▅▅▅▅▅▅▅▅▅▅▅▅▅▅▅▅▅▅▅▅▅▅▅▅▅▅▅▅▅▅▅ temp │
│SM 2797 MHz   P0   Throttle: none            ▂▅▆▆▆▆▆▆▆▆▆▅▆▆▆▆▆▆▆▆▆▆▅▆▆▆▆▆▆▆▆▆▅▆▆ power│
└──────────────────────────────────────────────────────────────────────────────────────┘
 PID      GPU  MEM      TYPE  NAME
 3272042  0    -        C     burn
 q quit  ↑↓ select  s sort:mem  p pause  g gpu:all  ? help
```

`burn` is a small CUDA kernel loop I compiled with `nvcc` to keep the card busy. The `-` under MEM is not a bug; more on that below.

## What it does

```sh
vramble                    # live dashboard
vramble snapshot --json    # one reading, for scripts
vramble serve              # Prometheus /metrics and /healthz on :9393
vramble record             # sample to SQLite every 5s, keep 7 days
vramble query --since 24h  # min/avg/p95/max per GPU, plus top processes
```

The alerts live in the config file and run inside `serve`, `record` and the dashboard:

```toml
[[alerts]]
name = "gpu-hot"
metric = "temperature_c"
op = ">"
threshold = 83
for = "1m"
action = { webhook = "https://ntfy.sh/pick-a-long-random-topic", format = "text" }
```

An action can write a log line, run a shell command, or POST a webhook. With `format = "text"` the webhook body is just the message, which is exactly what [ntfy](https://ntfy.sh) wants, so my phone gets `[FIRING] gpu-hot: GPU 0 temperature_c = 86 (> 83 for 1m)` and a matching `[RESOLVED]` once the card cools down. I didn't write an ntfy integration; I didn't need one.

## How it fits together

I wrote a spec before any code, with four milestones: `snapshot`, then the dashboard, then the exporter, then recording and alerts. Each milestone had to end tagged, working, and checked on the real GPU. That checklist and its results live in the repo, in `docs/hardware-check.md`.

The architecture rule I care most about is **one path to the GPU**. Exactly one component (the sampler) ever calls NVML. It polls on an interval and broadcasts each snapshot to whoever is listening: the dashboard, the exporter, the recorder, the alert engine.

```text
            ┌───────────┐  Arc<Snapshot>  ┌─▶ dashboard
  NVML ───▶ │  sampler  │ ──broadcast──── ├─▶ /metrics (latest snapshot only)
            └───────────┘                 ├─▶ SQLite writer thread
                                          └─▶ alert engine
```

Here's the loop. NVML calls can block, so each sample runs on Tokio's blocking pool, and a failed sample is counted and logged instead of ending the loop:

```rust title="src/sampler.rs" github="https://github.com/jbirdkerr/vramble/blob/b42b773a279f806b18d02f16e00983bb44bbbbe6/src/sampler.rs#L131-L158"
    let mut ticker = tokio::time::interval(interval);
    ticker.set_missed_tick_behavior(MissedTickBehavior::Delay);
    let filter = Arc::new(filter);
    loop {
        ticker.tick().await;
        let (b, f) = (backend.clone(), filter.clone());
        let result = tokio::task::spawn_blocking(move || snapshot_once(b.as_ref(), &f)).await;
        match result {
            Ok(Ok(snap)) => {
                let ms = snap
                    .ts
                    .duration_since(UNIX_EPOCH)
                    .map(|d| u64::try_from(d.as_millis()).unwrap_or(u64::MAX))
                    .unwrap_or(0);
                stats.last_success_ms.store(ms, Ordering::Relaxed);
                // No subscribers is fine: sinks may come and go.
                let _ = tx.send(Arc::new(snap));
            }
            Ok(Err(e)) => {
                stats.errors.fetch_add(1, Ordering::Relaxed);
                tracing::warn!(error = %e, "sample failed");
            }
            Err(e) => {
                stats.errors.fetch_add(1, Ordering::Relaxed);
                tracing::error!(error = %e, "sampler task panicked");
            }
        }
    }
```

The payoff is in the exporter. A Prometheus scrape renders whatever snapshot is newest and never touches the GPU, so a scrape can't stall on the driver, and ten scrapers cost the same as one.

The second rule is that **everything runs without a GPU**. The `Backend` trait has two implementations: the real NVML one and a mock that either replays a JSON fixture or runs a seeded random walk. Every test uses the mock, so CI runs on stock GitHub runners with no NVIDIA hardware at all. That includes `TestBackend` snapshot tests of the dashboard at 120×40 and 70×24, and the exporter's output going through `promtool check metrics`. The suite is 113 tests.

## How I built it

I'm newer to Rust than to the problem. I've spent years running services and watching dashboards, but I hadn't shipped a Rust binary. So I built vramble with Claude, Anthropic's coding assistant, writing most of the code.

My job was the parts I know: the spec, the scope, and checking the result. Claude stopped after each milestone so I could check it on my own GPU before going on. I made the calls on what to cut (Kubernetes) and what not to build (a dedicated ntfy integration). Every place the build departs from the spec is written down with a reason in `docs/decisions.md`, so I can follow why the code is the way it is, even where I couldn't have written it myself yet.

I've learned a fair bit of Rust from reading those decisions and the code behind them, which was part of the point.

## Numbers from my machine

All of these come from the hardware checks, on WSL2 with driver 610.74:

- **The dashboard** drew its first frame with GPU data **119 ms** after launch. Over an 11-minute run under constant CUDA load, RSS stayed flat at **31.2 MB** and CPU averaged under 0.1%.
- **The exporter**, sampling every 5 s and scraped every 15 s, used **0.008% CPU**. A local Prometheus 3.16 scraped 23 `vramble_*` series with a scrape duration of 3.8 ms.
- **The recorder** takes about **0.3 KB per sample** on one GPU. A synthetic day at 5 s with two GPUs and three processes comes to 3.9 MB, against a 50 MB budget in the spec.
- **Alerts**: with a 5 s `for`, a rule fired once about 9 s after the load started (3 s of CUDA start-up plus the 5 s), and resolved once 6 s after it stopped. No repeats in between.

That 31 MB needs a footnote. The spec set a 30 MB ceiling, and vramble on the mock backend uses about 4.5 MB. The other 26 MB or so is the WSL2 NVML driver: it loads `libcuda` and allocates around 19 MB during init, before vramble does anything. vramble's own heap measures about 0.2 MB, and tuning the allocator changed nothing. I expect native Linux to come in lower, but I don't have a native Linux box with an NVIDIA card to prove it.

## The judgement calls

The spec described what I wanted. Building it showed where the real API disagreed, and every one of those departures is written down in `docs/decisions.md`. A few of the more interesting ones:

**Missing data is not an error.** The spec typed temperature, power and clocks as plain numbers. NVML can answer "not supported" for almost any field, depending on the card and driver, so nearly every field became an `Option`. A field the GPU can't report shows as `-`, gets logged once at debug level, and never takes the rest of the sample down with it. Only the index, UUID and memory totals are required; if those fail, that one device is skipped and the others are still reported.

**WSL2 can't attribute memory to processes.** Under WSL2 the GPU sits behind Windows' display driver model, and NVML lists CUDA processes started inside WSL but reports their memory as "not available". `nvidia-smi` doesn't do better; it shows the same process as `[Not Found]`. vramble resolves the process name from `/proc` and shows `-` for memory. The exporter skips the per-process memory series entirely rather than publishing a 0 that someone would graph as real.

**Metric names are API.** vramble writes the Prometheus text format by hand instead of using a client library. Each scrape renders the latest snapshot from scratch, so a process that exits simply disappears on the next sample, and there's no registry to leak stale series. The throttle metric always exports all nine NVML reasons as 0 or 1, so series don't come and go as the card throttles, and `max by (reason)` just works.

**Alerts need hysteresis in both directions.** Each rule and GPU pair moves through three states:

```text title="src/sinks/alerts.rs" github="https://github.com/jbirdkerr/vramble/blob/b42b773a279f806b18d02f16e00983bb44bbbbe6/src/sinks/alerts.rs#L6-L8"
  OK ──cond true──▶ Pending ──true for `for`──▶ Firing ──false for `for`──▶ OK
         ▲             │                          │
         └──cond false─┘                          └─ true again: stays Firing
```

The same `for` applies on the way down as on the way up, so a temperature hovering around the threshold doesn't flap and send a notification every few seconds. Actions run on the two transitions and never on every sample. The engine takes the current time as an argument, so the tests drive it with a fake clock instead of sleeping.

**A dependency advisory can raise your minimum Rust.** Midway through, `cargo deny` flagged the SQLite bundled with `rusqlite` 0.40 (RUSTSEC-2026-0459, uninitialized reads from a crafted WAL file). The fix needed `rusqlite` 0.41, which needs Rust 1.89. I raised the minimum supported Rust version rather than ship the vulnerable SQLite. Another advisory, `humantime` going unmaintained, was fixed by replacing it with the 40-line duration parser vramble actually needed.

**It never changes anything.** vramble reads; it never sets a power limit or a clock. Its systemd unit runs as a dynamic user with an empty capability set, a read-only filesystem, and no writable-and-executable memory, which is about as little as a service can be allowed to do and still read a GPU.

## What it doesn't do

- **Other vendors.** It's NVIDIA only. The backend trait leaves room for AMD or Intel, but neither exists.
- **More than one machine.** Aggregating across hosts is Prometheus's job, not vramble's.
- **Kubernetes.** The first draft of the spec attributed GPU processes to pods. I dropped it, because this is a desktop tool and I don't run GPU workloads on Kubernetes at home.
- **Native Linux, verified.** Every hardware result above is from WSL2. The code doesn't care, but I haven't run it on bare-metal Linux with a real card.

## Try it yourself

1. Download a tarball for x86_64 or aarch64 Linux from the [releases page](https://github.com/jbirdkerr/vramble/releases), or build it with Rust 1.89 or newer: `cargo install --git https://github.com/jbirdkerr/vramble --tag v0.2.1`. Nothing CUDA-related is needed to build; at runtime it only needs the NVIDIA driver's `libnvidia-ml.so.1`.
2. Run `vramble check` to see what your card and driver support, then `vramble` for the dashboard.
3. No NVIDIA card? `vramble --backend mock --mock-seed 1` runs the same dashboard on simulated GPUs.
4. For graphs, run `vramble serve` and point Prometheus at port 9393. The repo has a scrape config and a hardened systemd unit in `deploy/`.

If you run it on native Linux, or on a card with ECC, I'd like to hear what it shows in the comments below.
