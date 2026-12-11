# Release decision: v1.0.0

**Date:** 11 Dec 2026 · **Release owner:** Priya (Manager) · **Prepared by:** Rohan Aviral · **PR:** [#2 feat(frontend): --port flag for local runs](https://github.com/Aviral-Rohan/devops-project-07-ci-image-publish/pull/2)

## Situation

v1.0.0 was due at 6 pm. Neha's last PR passed all tests, but the frontend image failed the vulnerability gate, so GitHub blocked the merge.

## Facts given to Priya

| | |
|---|---|
| Finding | `minimist` 1.2.5 (added in PR #2, reused from an old project) |
| CVE | CVE-2021-44906, prototype pollution |
| Severity | CRITICAL (CVSS 9.8) |
| Fix available | Yes: 1.2.6 and later (latest 1.2.8) |
| Everything else | Debian layer and all other packages: 0 CRITICAL. API image passed |
| Evidence | `trivy-frontend` artifact on run 48676748091 |

**Exposure:** minimist only reads the container's start-up arguments, which we set, not data from website visitors. Real-world risk to BrewCart is low. But the client scans delivered images, and a CRITICAL with a known fix would fail their check.

**Safe right now:** main at `sha-1fe1617`, both images scanned with 0 CRITICAL.

## Options

| | Option | Time | Risk |
|---|---|---|---|
| A | Release v1.0.0 from current main; merge PR #2 after the fix, in the next release | Now | The `--port` flag (local-dev only) misses v1.0.0 |
| B | Neha upgrades minimist to 1.2.8, CI re-runs, release with the flag | ~15 min | Small last-minute change, but fully tested and scanned |
| C | Ship as is, with the CVE accepted until a date | Now | Not recommended: a fix exists and the client's scanner will flag it |

Suggestion given: **B** if CI is green by 5:45, otherwise **A**. Neha's branch was not changed by DevOps.

## Decision

**Priya: B, with A as the fallback at 5:45.**

## Outcome

| Time (UTC) | Event |
|---|---|
| 23:54 | PR #2 run: `frontend-image` fails on CVE-2021-44906; merge blocked |
| 00:36 | Neha pushes `d37fb0d` (minimist 1.2.8); all 5 checks green, frontend scan 0 CRITICAL |
| 00:47 | PR #2 merged as `d80d114`; `sha-d80d114` images published |
| 00:55 | `v1.0.0` tagged on `d80d114`; `1.0.0` and `1.0` published for both images |

Released digest (API): `sha256:da5ae9ef5331100d9d21ec2dcd1a055025a6de290fbc12d509cb06c2004e083f`

## Follow-ups

- Copying dependencies from old projects bypasses review: add `npm audit --omit=dev` to the frontend test job so it fails before the image stage.
- Consider Dependabot or Renovate for automatic dependency upgrade PRs.
