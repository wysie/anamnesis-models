# Anamnesis Models

Official embedding model release assets for Anamnesis.

This repository intentionally keeps model binaries in GitHub Releases rather than in git history. Anamnesis downloads named models on first use, verifies the pinned SHA-256, and caches them under the user's platform cache directory.

## Releases

- `v0.1.0`
  - `potion-base-8M.tar.gz` — 256-dimensional static embedding model
  - `potion-base-32M.tar.gz` — 512-dimensional static embedding model

## Use

Anamnesis users normally do not download these files manually. Configure Anamnesis with an official model name and explicit download permission:

```bash
ANAMNESIS_EMBEDDER=potion-base-32M \
ANAMNESIS_ALLOW_MODEL_DOWNLOADS=1
```

The Anamnesis registry pins the release tag, asset name, dimension, and SHA-256 checksum.
