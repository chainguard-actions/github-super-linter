<!-- markdownlint-disable -->

# Hardening Report: github--super-linter/v7

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **github--super-linter/v7** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image points to a mutable tag, not an immutable SHA256 digest: `image: "docker://ghcr.io/super-linter/super-linter:v7.1.0"`. Anyone who can push to that tag can change the image that runs. Pin it as ghcr.io/super-linter/super-linter@sha256:<digest> # v7.1.0.

Locations:

- `action.yml:7`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image to docker://ghcr.io/super-linter/super-linter:v7.1.0@sha256:83a2361d90aa21e7894e86fe20e7cf0fe7f1560a56431da3aed6ae4c8155457a, keeping the docker:// scheme and the inline tag.

