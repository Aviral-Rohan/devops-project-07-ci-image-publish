# Incident: registry token captured in a screenshot

**Date:** 11 Dec 2026 · **Severity:** Medium (credential exposure, no misuse found) · **Status:** Resolved

## What happened

While creating the Docker Hub access token for CI (`github-actions-p07`), I took a screenshot of Docker Hub's "Copy access token" page for the project write-up. That page shows the full token value once. The screenshot was saved in the project's screenshot inbox, where it would have gone into the documentation PDF and the package zip.

The problem was caught at review, before anything was committed, published or shared.

## Why it matters

The token had Read & Write access to the Docker Hub repositories. Anyone with the image could push their own image as `rohanaviral/brewcart-api`: exactly the supply-chain risk this project exists to prevent.

## Response

| Step | Action |
|---|---|
| Contain | Moved the screenshot out of the inbox, then deleted it permanently |
| Revoke | Deleted the `github-actions-p07` token on Docker Hub |
| Replace | Generated a new token (Read & Write, 90-day expiry); pasted it straight into the GitHub secret `DOCKERHUB_TOKEN`; no screenshot |
| Verify | Token list shows only the new token (created 04:26) and the Docker Desktop token; CI logged in and pushed successfully with the new one |
| Check | Docker Hub tag lists show only tags pushed by CI runs |

## Rule going forward

- A secret that appears in a screenshot, log, chat, ticket or commit is **leaked**. Revoke and replace it; don't evaluate whether anyone saw it.
- Screenshot the **list** of tokens or secrets (names, scopes, dates), never the creation page.
- Registry tokens: least scope (no Delete) and an expiry date.
