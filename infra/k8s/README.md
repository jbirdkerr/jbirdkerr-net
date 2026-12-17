# Blog on the home k8s cluster

Serves the Astro blog from the Raspberry Pi cluster, with Cloudflare caching in
front so almost no traffic reaches the Pis. GitHub Pages keeps deploying in
parallel (`deploy.yml`) until DNS is cut over.

```text
push to main (blog/**)
  └─ .github/workflows/blog-image.yml   build arm64 nginx image -> ghcr.io/jbirdkerr/jbirdkerr-blog:main-<sha>-<ts>
       Flux ImageRepository/ImagePolicy  sees the newer tag
       Flux ImageUpdateAutomation        commits the tag into blog/deployment.yaml ([skip ci])
       Flux Kustomization "blog"         rolls out the Deployment
  └─ blog-image.yml "rollout" job       waits for /version.json == commit SHA, then purges Cloudflare

visitor -> Cloudflare edge (cache) -> Tunnel -> cloudflared pods -> Service site/blog -> nginx pods
```

| Path | What it is |
| --- | --- |
| `blog/` | `site` namespace: nginx Deployment (2 replicas, spread across nodes), Service, PodDisruptionBudget |
| `cloudflared/` | `cloudflared` namespace: 2 tunnel connectors using a remotely managed tunnel token |
| `flux/` | Flux objects: this repo as a `GitRepository`, the two `Kustomization`s, and image automation |
| `../../blog/Dockerfile`, `../../blog/nginx.conf` | Image build and nginx config; `Cache-Control` headers there drive the edge TTLs |

## Caching

`blog/nginx.conf` sets the headers, and Cloudflare is told to respect them:

| Path | Cache-Control | Why |
| --- | --- | --- |
| `/_astro/*` | `public, max-age=31536000, immutable` | Content-hashed file names |
| HTML, feeds, everything else | `public, max-age=60, s-maxage=86400` | Edge keeps it a day; CI purges on deploy |
| 404s | `public, max-age=60, s-maxage=300` | Don't pin missing pages at the edge |
| `/version.json`, `/healthz` | `no-store` | Polled by CI and probes |

## One-time setup

1. **Flux with image controllers.** Bootstrap Flux with
   `--components-extra=image-reflector-controller,image-automation-controller`
   (or re-bootstrap an existing install with that flag).
2. **Deploy key with write access.** Image automation pushes tag bumps to `main`:
   ```sh
   flux create secret git jbirdkerr-site-deploy-key \
     --url=ssh://git@github.com/jbirdkerr/jbirdkerr-net
   ```
   Add the printed public key under the repo's Settings > Deploy keys with
   **Allow write access**. If `main` has branch protection, allow this key to push.
3. **First image.** Run the `Blog image (k8s)` workflow once (Actions tab >
   Run workflow). Then open the package on GitHub (Packages > `jbirdkerr-blog` >
   Package settings) and set visibility to **Public**, since new packages can
   start private. Until an image exists, the `blog` Deployment shows
   `ImagePullBackOff` on its placeholder tag.
4. **Tunnel.** In Cloudflare (Zero Trust > Networks > Tunnels), create a tunnel,
   copy its token, and add a public hostname. Start with a staging hostname such
   as `next.jbirdkerr.net` → `http://blog.site.svc.cluster.local`. Then:
   ```sh
   kubectl create namespace cloudflared
   kubectl -n cloudflared create secret generic cloudflared-token --from-literal=token=<TUNNEL_TOKEN>
   ```
5. **Hook it up to Flux.** From your Flux fleet repo, include `infra/k8s/flux`,
   or apply it once: `kubectl apply -k infra/k8s/flux`.
6. **Cloudflare Cache Rule.** Rules > Cache Rules > new rule for hostname
   `jbirdkerr.net` (and the staging hostname): *Eligible for cache*, Edge TTL
   *Use cache-control header if present*, Browser TTL *Respect origin*.
7. **CI settings** (repo Settings > Secrets and variables > Actions):
   - variable `BLOG_K8S_URL` = `https://next.jbirdkerr.net` (later `https://jbirdkerr.net`)
   - variable `CLOUDFLARE_ZONE_ID` = the zone ID from the domain's Overview page
   - secret `CLOUDFLARE_CACHE_PURGE_TOKEN` = an API token with only *Zone > Cache Purge* on that zone

   Each is optional; the rollout and purge steps skip when theirs is unset.

## Cutover from GitHub Pages

1. Check the staging hostname end to end: pages, `/about` → `/about/` redirect,
   a 404, comments, RSS, and `cf-cache-status: HIT` on a second request.
2. Point the tunnel's public hostname at `jbirdkerr.net` (and `www` if used).
   Cloudflare replaces the GitHub Pages DNS records with the tunnel's CNAME.
3. Set `BLOG_K8S_URL` to `https://jbirdkerr.net`.
4. Once it has been stable for a while, remove the GitHub Pages steps from
   `deploy.yml`, change the `blog` unit's `host` in `deploy/units.toml`, and turn
   off Pages in the repo settings.

## Operating

```sh
flux get images all -A                 # latest tag Flux sees and selected
flux get kustomizations blog cloudflared
kubectl -n site rollout status deploy/blog
curl -s https://jbirdkerr.net/version.json
```

**Rollback:** `git revert` the Flux tag-bump commit (or the bad blog change)
and push. Flux applies the older tag, or CI builds a new image from the revert.
To pin a version during an incident, suspend automation first:
`flux suspend image update blog`, edit the tag in `blog/deployment.yaml`, push,
and `flux resume image update blog` afterwards.
