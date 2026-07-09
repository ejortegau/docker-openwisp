# Building OpenWISP images for ARM64

This fork exists to build OpenWISP's application images for **linux/arm64** and
publish them to GitHub Container Registry (GHCR). Upstream's
`openwisp/openwisp-*` images on Docker Hub are **amd64-only**, so they fail with
`exec format error` on an arm64 cluster (a Raspberry Pi k3s cluster, in this
case). Building here on a native arm64 runner produces working arm64 images with
no emulation.

## Branch layout

| Branch | Role |
|--------|------|
| `master` | Pristine mirror of `openwisp/docker-openwisp@master`. Keep in sync with `gh repo sync ejortegau/docker-openwisp --source openwisp/docker-openwisp`. Never commit here. |
| `arm64-ghcr` (default) | Holds **only** the build workflow (`.github/workflows/build-arm64-ghcr.yml`) and this doc. Version-agnostic. |
| `arm64-<version>` (e.g. `arm64-25.10.4`) | Cut from the upstream **release tag** of the same version, plus any arm64-specific source patches (dependency pins). This is what actually gets built. |

`workflow_dispatch` requires the workflow to live on the default branch, which is
why `arm64-ghcr` is the default. The workflow checks out whatever `ref` you pass
it, so the per-version source (with patches) lives on the `arm64-<version>`
branch and the workflow is shared.

## What gets built (and what doesn't)

Built and pushed to `ghcr.io/ejortegau/openwisp-*:<version>` (5 runtime images):
`dashboard`, `api`, `websocket`, `nginx`, `postfix`. (`celery`/`celery-beat`
reuse the `dashboard` image.)

Deliberately **not** built:
- `base` — a build-time parent baked into the derived images; never pulled at runtime.
- `nfs`, `openvpn` — not used by the deployment (and `openvpn`'s base `lisenet/openvpn` is amd64-only).
- `freeradius` — its base `freeradius/freeradius-server` is amd64-only. Needs an
  arm64 rebase before it can be built. Until then the RADIUS container is omitted
  from the deployment.

Data-layer images are handled outside this fork by the k8s manifest:
`postgres` uses `imresamu/postgis` (arm64), `redis`/`influxdb` are already multi-arch.

## Build a new version

1. Cut a branch from the upstream release tag and apply any needed pins:
   ```bash
   git fetch origin --tags
   git checkout -b arm64-<version> <version>
   # edit images/openwisp_base/requirements.txt with pins (see "Dependency drift")
   git commit -am "arm64 pins for <version>"
   git push -u origin arm64-<version>
   ```
2. Trigger the build (native arm64 runner, pushes to GHCR via `GITHUB_TOKEN`):
   ```bash
   gh workflow run build-arm64-ghcr.yml -R ejortegau/docker-openwisp \
     -f ref=arm64-<version> -f version=<version>
   ```
3. First build only: make the 5 GHCR packages **public** (Package settings →
   Danger Zone → Change visibility → Public) so the cluster can pull without a
   secret. Verify: `skopeo inspect --no-creds docker://ghcr.io/ejortegau/openwisp-dashboard:<version>`.
4. Point the consumer at them: set `openwisp.image_owner` / `openwisp.version` in
   home-infra's `ansible/playbooks/k3s-services/openwisp.yaml`.

## Dependency drift (why images/openwisp_base/requirements.txt pins versions)

Building an **old release today** lets `pip --upgrade` pull newer transitive
dependencies than the release was tested with. Concrete example that bit us on
`25.10.4`: pip resolved `cryptography==49`, which dropped the `GEN_EMAIL` binding
that `pyOpenSSL` still references, so `import OpenSSL` crashed the dashboard on
startup. Upstream's amd64 release image shipped `cryptography==48.0.0`.

Fix: pin the offending package(s) in `images/openwisp_base/requirements.txt` (it
is installed *after* the OpenWISP modules, so its pins win). To find the
known-good versions, read them out of the upstream release image without running
it (works cross-arch):

```bash
docker pull --platform linux/amd64 docker.io/openwisp/openwisp-dashboard:<version>
cid=$(docker create docker.io/openwisp/openwisp-dashboard:<version>)
docker export "$cid" | tar -t | grep -oE 'site-packages/[A-Za-z0-9_.-]+-[0-9][^/]*\.dist-info/$'
docker rm "$cid"
```

## The workflow

`.github/workflows/build-arm64-ghcr.yml`:
- Runs on `ubuntu-24.04-arm` (native arm64 GitHub-hosted runner; free for public repos).
- `make base-build` then `docker compose build <services>` for the arm64-clean
  services only (excludes `openvpn`/`freeradius`).
- Tags and pushes the 6 runtime images to `ghcr.io/<owner>/openwisp-*:<version>`.
- Inputs: `ref` (git ref to build) and `version` (published image tag).
