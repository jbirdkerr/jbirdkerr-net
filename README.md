# jbirdkerr.net monorepo

This repository contains the Astro personal site at [jbirdkerr.net](https://jbirdkerr.net) and the experiments and services hosted on its subdomains. The site lives in `blog/`; apps and backend services live in `apps/`.

## Projects

| Project | Source | What it is | Hosting / status |
| --- | --- | --- | --- |
| Personal site and blog | [`blog/`](blog/) | Astro blog, about page, and project index | GitHub Pages at `jbirdkerr.net`; moving to the home k8s cluster behind Cloudflare ([`infra/k8s/`](infra/k8s/README.md)) |
| Boopmaster 3000 | [`apps/boopmaster/`](apps/boopmaster/) | Interactive Henry photo with eye effects, snoot boops, party mode, and a metrics panel | Cloudflare Pages at `boopmaster3000.jbirdkerr.net` |
| DigDog | [`apps/digdog/`](apps/digdog/) | Go and Ebitengine card-matching game compiled to WebAssembly | Cloudflare Pages at `digdog.jbirdkerr.net`; main workflow |
| Metrics worker | [`apps/metrics-worker/`](apps/metrics-worker/) | Python Cloudflare Worker that proxies PostHog traffic and serves Supabase-backed metrics | `metrics-api.jbirdkerr.net` |
| Metrics database | [`db/supabase/`](db/supabase/) | Supabase configuration and PostgreSQL migrations for site metrics | Used by the metrics worker |
| AppOps | [`infra/appops/`](infra/appops/) | Pulumi (Go) project that provisions per-app PostgreSQL schemas, roles, and grants and publishes credentials to Cloudflare Secrets Store | Applied by hand, not by CI |
| URL shortener | [`apps/url-shortener/SPEC.md`](apps/url-shortener/SPEC.md) | Design specification; the service is not implemented or in the active deployment workflow | Planned |

More detail: [blog](blog/README.md), [Boopmaster](apps/boopmaster/README.md), [DigDog](apps/digdog/README.md), [metrics-worker docs](apps/metrics-worker/docs/README.md), [AppOps](infra/appops/README.md), and the [URL shortener spec](apps/url-shortener/SPEC.md).

## Repository map

```text
.
├── .github/workflows/       # CI and deployment workflows
├── apps/
│   ├── boopmaster/          # Static JavaScript site
│   ├── digdog/              # Go / WebAssembly game
│   ├── metrics-worker/      # Python Worker, tests, and docs
│   └── url-shortener/       # Current design spec
├── blog/                    # Astro site
├── db/supabase/             # Database config, schemas, migrations, and pgTAP tests
├── infra/appops/            # Pulumi (Go) per-app database roles and credentials
├── infra/k8s/               # Blog on the home k8s cluster: manifests, cloudflared, Flux
├── deploy/units.toml        # Main workflow's affected-unit manifest
├── scripts/                 # CI helper scripts
├── tests/boopmaster/        # Playwright smoke tests (kept out of the deployed app)
├── pants.toml               # Pants configuration
└── repo-spec.md             # Draft deployment design
```

## Local development

Use the toolchain required by the unit you are working on. The blog requires Node.js 22.12 or newer; DigDog's Go version is declared in `apps/digdog/go.mod`.

### Blog

```sh
cd blog
npm ci
npm run dev      # http://localhost:4321
npm run build
```

### Repository checks

From the repository root:

```sh
uv run pre-commit run --all-files
./pants test ::
```

For DigDog's Go formatting, WebAssembly vet/build, and unit tests:

```sh
cd apps/digdog
./check.sh
```

Boopmaster smoke tests:

```sh
cd tests/boopmaster
npm ci
npx playwright install chromium
npx playwright test
```

Database tests (pgTAP, needs the Supabase CLI and Docker):

```sh
cd db
supabase start
supabase test db
```

AppOps Go checks:

```sh
cd infra/appops
gofmt -l . && go vet ./... && go test ./...
```

The metrics-worker tests are also run by the repository's pre-commit and CI workflows. For unit-specific setup, see the README or docs in that unit.

## CI and deployments

- [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) validates pull requests and pushes targeting `main`. These validation jobs run in parallel on every run: lint and script tests (pre-commit), Pants tests, Boopmaster smoke tests, and DigDog's Go tests and WebAssembly build.
- Two more jobs run only when their paths change: `db-tests` (pgTAP, for changes under `db/supabase/`) and `appops-tests` (for `infra/appops/` or any `apps/*/appops.yaml`). The deploy job does not wait for them.
- The deploy job runs on pushes to `main` and manual dispatch, after the four always-on validation jobs pass. It detects affected units and deploys Boopmaster, DigDog, the metrics worker, and the blog. Its Supabase migration step is normally a no-op: the Supabase GitHub integration applies `db/supabase/migrations/` when changes reach `main`.
- [`deploy/units.toml`](deploy/units.toml) and [`scripts/detect_changed_units.py`](scripts/detect_changed_units.py) map changed paths to affected units. The `appops` unit is detection-only; AppOps is applied by hand.
- [`.github/workflows/blog-image.yml`](.github/workflows/blog-image.yml) runs on `main` pushes that touch `blog/`: it builds an arm64 nginx image of the blog, pushes it to `ghcr.io/jbirdkerr/jbirdkerr-blog`, waits for Flux to roll it out on the home cluster, then purges Cloudflare. It runs alongside the GitHub Pages deploy until cutover; see [`infra/k8s/README.md`](infra/k8s/README.md).
- The URL shortener is still a specification, not a deployed service.

Production deployments and database migrations run through GitHub Actions. Do not run a manual production deploy or migration unless explicitly requested. Never commit `.env` files, tokens, service-role keys, or other credentials.

## License

This repository is licensed under [AGPL-3.0](LICENSE).
