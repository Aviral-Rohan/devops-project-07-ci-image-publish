# Images in CI: cheat sheet (Project 07)

Every command and workflow key used in this project.

## Reusable workflows

| Key | What it does |
|---|---|
| `on: workflow_call` | This workflow can only be called by another workflow |
| `inputs.<name>: { type, required, default }` | Arguments, read as `${{ inputs.name }}` |
| `secrets.<NAME>: { required: true }` | Secrets the caller must pass |
| `uses: ./.github/workflows/build-image.yml` | Call it (a job-level `uses`, no `runs-on`) |
| `with:` | Pass inputs |
| `secrets: inherit` | Pass all of the caller's secrets |
| `needs: api` | Wait for the `api` job, including every matrix copy |
| Check name | `<caller job> / <called job name>`, e.g. `api-image / Image (api)` |
| `push: ${{ github.event_name == 'push' }}` | `true` on a push to main or a tag; `false` on a PR |

## Docker actions (pinned)

| Action | Version | Used for |
|---|---|---|
| `docker/setup-buildx-action@f87e5991…` | v4.4.1 | BuildKit builder with cache export |
| `docker/metadata-action@dc802804…` | v6.2.0 | Tags and OCI labels from the git context |
| `docker/build-push-action@c3c9e263…` | v7.4.0 | Build; `load: true` for scanning, `push: true` to publish |
| `docker/login-action@8aa5831f…` | v4.8.0 | Registry login with secrets |
| `aquasecurity/trivy-action@ed142fd0…` | v0.36.0 | Vulnerability scan (Trivy `version: v0.76.1`) |
| `actions/upload-artifact@cf430e03…` | v7.0.2 | Keep the scan report |

To find a SHA for a release: open the action's Releases page → the tag → copy the full commit SHA. Keep the version in a comment.

## Tags

| metadata-action rule | Produces |
|---|---|
| `type=sha,prefix=sha-,format=short` | `sha-d80d114` |
| `type=semver,pattern={{version}}` | `1.0.0` (only on a `v1.0.0` tag) |
| `type=semver,pattern={{major}}.{{minor}}` | `1.0` |
| `flavor: latest=false` | Never adds `latest` |

## Caching

```yaml
cache-from: type=gha,scope=api
cache-to: type=gha,mode=max,scope=api
```

`type=gha` stores layers in the GitHub Actions cache. `mode=max` also caches intermediate stages (the builder stage). `scope` keeps the API and frontend caches apart.

## Trivy gate

| Input | Value | Why |
|---|---|---|
| `severity` | `CRITICAL` | The release gate (HIGH is reviewed, not blocking) |
| `ignore-unfixed` | `true` | Only fail on problems with an available fix |
| `exit-code` | `'1'` | Fail the job, which blocks the merge |
| `format` / `output` | `table` / `trivy-<service>.txt` | Readable report saved as a file |
| `if: always()` on show and upload | | The report survives a failed scan |

## Secrets

| Do | Don't |
|---|---|
| Repository secrets: `DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN` | Put a token in a file, a commit, a screenshot or chat |
| Access token, Read & Write, with expiry | Use your Docker Hub password |
| Exact names (case-sensitive) | Rely on errors: a misnamed secret is silently empty |

## Registry and digests

```bash
docker buildx imagetools inspect rohanaviral/brewcart-api:1.0.0 | head -4   # digest without pulling
docker run --rm -d --name api-v1 -p 5050:5000 \
  rohanaviral/brewcart-api@sha256:<64 hex>                                    # run by digest
curl -s localhost:5050/health
docker stop api-v1
```

`image@sha256:<64 hex>`: exactly one `sha256:`. Two gives `invalid reference format`.

## Release

```bash
git switch main && git pull
git tag -a v1.0.0 -m "v1.0.0: images built, scanned and published by CI (OPS-107)"
git push origin v1.0.0
```

## Docker Desktop won't start (macOS)

```bash
docker info --format '{{.ServerVersion}}'          # version = engine running
pgrep -l -f "com.docker.backend|com.docker.virtualization"
docker context ls                                    # * on desktop-linux
osascript -e 'quit app "Docker"'                     # clean restart
pkill -f com.docker.virtualization; pkill -f com.docker.backend
open -a Docker
```
