# Brifel Public Releases & Update Manifests

This directory contains release manifests, checksums, and local build artifacts for Brifel Desktop (`https://github.com/brifel/brifel-releases`).

## Layout

- `latest.json` — Latest release manifest pointing to GitHub Release download URLs.
- `releases/1.0.0/manifest.json` — Version-pinned release manifest.
- `releases/1.0.0/checksums.txt` / `SHA256SUMS` — SHA-256 checksums for all artifacts.
- `releases/1.0.0/brifel-1.0.0-*` — Built installer and update archives (ignored by `.gitignore` so they can be uploaded directly as GitHub Release assets on tag `v1.0.0`).
