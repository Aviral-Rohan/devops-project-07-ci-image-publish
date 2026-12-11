# Project 07: Build, Scan and Publish Images in CI

[![CI](https://github.com/Aviral-Rohan/devops-project-07-ci-image-publish/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Aviral-Rohan/devops-project-07-ci-image-publish/actions/workflows/ci.yml)

**Real-World DevOps Projects** · Part 7 of 20 · Phase 2: Delivery · Rohan Aviral

> **Ticket OPS-107 from Arjun (Senior DevOps).** Images are still built on laptops and pushed as `:latest`. Nobody knows which commit is running. I want every merge to main to publish a scanned image tagged with the commit SHA, and tags to publish a versioned release.

This repo is **BrewCart** (Flask pricing API + Express frontend) with a pipeline where **the only way an image reaches Docker Hub is through CI**: tests first, then build, a Trivy vulnerability gate, and a push tagged with the commit SHA. Git tags publish semver images. One reusable workflow serves both services, and every third-party action is pinned to a full commit SHA.

📄 Full step-by-step write-up with screenshots: **[Project_07_CI_Image_Publish.pdf](https://github.com/Aviral-Rohan/devops-project-07-ci-image-publish/releases/download/v1.0.0/Project_07_CI_Image_Publish.pdf)** (attached to the v1.0.0 release)
🏷️ Release: [v1.0.0: images built, scanned and published by CI](https://github.com/Aviral-Rohan/devops-project-07-ci-image-publish/releases/tag/v1.0.0)
🐳 Images: [rohanaviral/brewcart-api](https://hub.docker.com/r/rohanaviral/brewcart-api/tags) · [rohanaviral/brewcart-web](https://hub.docker.com/r/rohanaviral/brewcart-web/tags)
⬅️ Previous: [Project 06, CI with GitHub Actions](https://github.com/Aviral-Rohan/devops-project-06-github-actions-ci) · ➡️ Next: Project 08, Deploy to a Server with Rollback

---

## In plain words

Before, anyone could build an image on their laptop and put it on the shelf labelled `latest`. Nobody could tell which code was inside, or whether it had been tested or checked for security holes.

- **Only the robot can stock the shelf.** Images are built and pushed by GitHub Actions, never from a laptop.
- **Tests first.** No image is built until the tests for that service pass.
- **A security guard checks every box.** Trivy scans each image and stops it if it finds a CRITICAL problem that has a fix.
- **Every box carries a fingerprint.** Each image is tagged with the commit it came from (`sha-d80d114`), so you always know exactly what's running.
- **Releases get real version labels.** Pushing a git tag `v1.0.0` publishes `1.0.0` and `1.0`. There is no `latest`.
- **Pull requests rehearse.** A PR builds and scans the images but never publishes them.

---

## How images are published

```
pull request ──► tests ──► build ──► Trivy scan ──► (stop: nothing is pushed)

push to main ──► tests ──► build ──► Trivy scan ──► login ──► push  sha-<commit>

tag v1.2.3  ──► tests ──► build ──► Trivy scan ──► login ──► push  sha-<commit>, 1.2.3, 1.2
```

| Workflow | Role |
|---|---|
| [`.github/workflows/ci.yml`](.github/workflows/ci.yml) | Lint and test (API on Python 3.12 and 3.13, frontend on Node 22), then call the image workflow once per service with `needs:` |
| [`.github/workflows/build-image.yml`](.github/workflows/build-image.yml) | Reusable (`workflow_call`): Buildx build with GitHub cache → Trivy gate → upload report → log in → push → write digest to the run summary |

```yaml
  api-image:
    needs: api                                  # both API test jobs must pass
    uses: ./.github/workflows/build-image.yml
    with:
      image: rohanaviral/brewcart-api
      context: api
      push: ${{ github.event_name == 'push' }}  # false on pull requests
    secrets: inherit
```

### Rules the pipeline enforces

| Rule | How |
|---|---|
| Images only from CI | Registry login only exists in CI, using a Docker Hub token with Read & Write (no Delete) stored as a repository secret |
| Secrets never in plain text | `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` as GitHub secrets; masked as `***` in logs |
| Build only after tests pass | `needs: api` / `needs: frontend` |
| No fixable CRITICAL vulnerability ships | Trivy 0.76.1, `severity: CRITICAL`, `ignore-unfixed: true`, `exit-code: 1`; the report is uploaded even when the scan fails |
| Every image traces to a commit | `docker/metadata-action`: `type=sha` → `sha-<7 chars>` |
| Releases are versioned | `type=semver` → `1.0.0` and `1.0` on `v*.*.*` tags |
| No `:latest` | `flavor: latest=false` |
| Merges are blocked by a red image | 5 required checks on `main`, including `api-image / Image (api)` and `frontend-image / Image (frontend)`, no bypass |
| Supply-chain safety | Every third-party action is pinned to a full commit SHA (see below) |

Full tagging rules: [`docs/tagging-policy.md`](docs/tagging-policy.md)

![Tests on the left, image jobs on the right](docs/screenshots/03-pipeline-graph.jpg)

### Why actions are pinned to a commit SHA

```yaml
uses: aquasecurity/trivy-action@ed142fd0673e97e23eac54620cfb913e5ce36c25 # v0.36.0
```

In March 2026 attackers took over the Trivy GitHub Action and force-pushed malicious code onto its existing version tags ([CVE-2026-33634](https://github.com/aquasecurity/trivy/security/advisories/GHSA-69fq-xp46-6x23)). Every pipeline using `@v0.x` ran their code. A tag can be moved; a commit SHA can't. The comment keeps the version readable, and the SHAs were looked up from each action's release page.

---

## Results

| Check | Result |
|---|---|
| PR #1 (the pipeline itself) | 5 checks green; images built and scanned, **Log in and Push skipped** |
| Image job on a merge | ~1 min 20 s: build 22 s, Trivy scan 16 s, push 10–15 s |
| First publish | `brewcart-api:sha-1fe1617` (47.08 MB) and `brewcart-web:sha-1fe1617` (81.38 MB), no `latest` |
| Traceability | `git log` → `1fe1617` = Docker Hub tag `sha-1fe1617` |
| Trivy on main | API: Debian 13 and 12 Python packages, **0 CRITICAL**; frontend: Debian 13 and every `node_modules` package, **0 CRITICAL** |
| Release `v1.0.0` | `1.0.0`, `1.0` and `sha-d80d114` for both images |
| Same image, three tags | `1.0.0` and `sha-d80d114` → digest `sha256:da5ae9ef…2004e083f` |
| Run by digest | `docker run rohanaviral/brewcart-api@sha256:da5ae9ef…` → `{"service":"api","status":"ok"}` |

![Release tags in Docker Hub, no latest](docs/screenshots/15-release-tags-no-latest.jpg)

---

## The twist: a CRITICAL an hour before release

The release was due at 6 pm. Neha's last PR added a `--port` flag to the frontend, using `minimist` 1.2.5 copied from an old project. Tests passed. The image scan didn't:

| Library | CVE | Severity | Installed | Fixed |
|---|---|---|---|---|
| `minimist` | CVE-2021-44906 (prototype pollution) | **CRITICAL** | 1.2.5 | 1.2.6 |

Only `frontend-image` went red. The API image passed, and GitHub showed **Merging is blocked**.

![The CRITICAL finding blocks the merge](docs/screenshots/10-critical-blocks-merge.jpg)

The dependency is Neha's code and shipping is Priya's decision, so I didn't patch it. I posted the facts and options on the PR:

- **How exposed:** minimist only parses the container's start-up arguments, which we control. The real-world risk is low, but the client scans images too, and a CRITICAL with a known fix would fail their check.
- **What was safe:** main (`sha-1fe1617`) was clean and could be released as it was.
- **Options:** (A) release from main without the flag; (B) Neha upgrades to 1.2.8 and CI re-runs, about 15 min; (C) ship with the CVE accepted until a date: not recommended, since a fix exists.

**Priya chose B, with A as the fallback.** Neha pushed `fix(frontend): upgrade minimist to 1.2.8 (CVE-2021-44906)`. All 5 checks went green, the PR was merged as `d80d114`, and `v1.0.0` was tagged from it. Full note: [`docs/release-decision-v1.0.0.md`](docs/release-decision-v1.0.0.md)

---

## What's inside

```
devops-project-07-ci-image-publish/
├── .github/workflows/
│   ├── ci.yml                  # tests → api-image / frontend-image; triggers: PR, push to main, v*.*.* tags
│   └── build-image.yml         # reusable: build → Trivy gate → report → login → push → summary
├── api/                        # Flask pricing API + hardened Dockerfile (Project 03)
├── frontend/                   # Express frontend + hardened Dockerfile (Project 03)
└── docs/
    ├── tagging-policy.md       # sha / semver tags, no latest, deploy by digest
    ├── release-decision-v1.0.0.md
    ├── incident-token-in-screenshot.md
    ├── ci-images-cheatsheet.md # every command and workflow key used here
    └── screenshots/
```

## Problems I hit

| Problem | Cause | Fix |
|---|---|---|
| `git push`: *Repository not found* | The GitHub repo hadn't been created yet | Created it (empty, no README), pushed again |
| `Cannot connect to the Docker daemon` | A stale Docker VM process from an earlier session (older PID) blocked the new engine | Quit Docker Desktop, `pkill -f com.docker.virtualization`, started it again |
| **Docker Hub token visible in a screenshot** | Took a screenshot of the "copy token" page | Treated it as leaked: deleted the file, **revoked the token**, generated a new one, never screenshotted it. See [`docs/incident-token-in-screenshot.md`](docs/incident-token-in-screenshot.md) |
| Secret saved as `ROHANAVIRAL` | Username typed into the *Name* box | Deleted; created `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN`. A misnamed secret resolves to an empty string with no error |
| Branch rule saved with **0** required checks | Ticked "Require status checks" without adding any | Added the 3 test checks, later the 2 image checks; verified through the GitHub API |
| `Cache save failed` warning | Both image jobs try to save the same Trivy DB cache in parallel | Harmless: the first save wins; image layers cache normally |
| `neha-fix.sh: No such file or directory` | Ran it from `~/Downloads`; the script path is relative to the repo | `cd` into the repo first |
| `docker: invalid reference format` | Pasted `@sha256:sha256:…`: the digest already starts with `sha256:` | `image@sha256:<64 hex>`, exactly one prefix |

## What I learned

- Build after tests, scan before push: a PR can rehearse the whole pipeline without publishing anything.
- One reusable workflow (`workflow_call` + inputs + secrets) beats two copies that drift apart.
- Tag images with the commit SHA for traceability, semver for humans, and **deploy by digest**, which is the only reference that can't change.
- `:latest` is just a tag that moves; it tells you nothing about what's running.
- Pin third-party actions to commit SHAs. Version tags can be rewritten, as the March 2026 Trivy incident showed.
- A secret that appears in a screenshot, log or chat is leaked. Revoke it, don't hope.
- When a gate fails before a release, give the decision-maker the facts, the real exposure, what's safe now and the options. The call is theirs.

## License

MIT. BrewCart and the team members named here are fictional, for training.
