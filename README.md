---
key: help:cross_container_restore
scope: help
title: "Cross-Container Restore Guideline (Gemini Environments API)"
---

# Cross-Container Restore Guideline (Gemini Environments API)

Use the **Gemini Environments Files REST API (`v1beta`)** to pull specific directories or files from a previous sandbox container into the current container.

## 1. Authentication & Secret Hygiene (CRITICAL)
- Pass the temporary API key via the request header:
  - `x-goog-api-key: <GEMINI_API_KEY>`
- Keep `<GEMINI_API_KEY>` **only in-memory or in an ephemeral environment variable** (e.g. `export GEMINI_API_KEY=...` in the single command).
- **NEVER** write the API key to `/workspace/.chat`, git commits, source files, or log files.
- **Immediately notify the user to revoke the temporary key** once the download completes.

## 2. List Directory / Files
- Endpoint:
  ```text
  GET https://generativelanguage.googleapis.com/v1beta/environments/{env_id}/files/{path}?recursive=true&page_size=200
  ```
- **Query parameter casing**: You **MUST** use snake_case `page_size=200` (NOT `pageSize`).
- **Pagination**: Continue fetching with `&page_token=<token>` while `nextPageToken` (or `next_page_token`) is present in the JSON response.

## 3. Download Raw File Bytes
- Endpoint:
  ```text
  GET https://generativelanguage.googleapis.com/v1beta/environments/{env_id}/files/{file_path}?alt=media
  ```
- **Skip directories**: Filter out entries where `type === "DIRECTORY"` or `isDirectory === true` before requesting `?alt=media`.

## 4. Archive Target
- Save restored files under:
  ```text
  /workspace/.chat/previous/<env_short_id>/
  ```
  (preserving relative paths from `{path}`).
- Verify downloaded files, then **immediately notify the user to revoke `<GEMINI_API_KEY>`**.
