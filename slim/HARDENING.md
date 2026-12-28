<!-- markdownlint-disable -->

# Hardening Report: github--super-linter--slim/v7

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **github--super-linter--slim/v7** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Docker action runs.image uses a mutable tag instead of a SHA digest: `image: "docker://ghcr.io/super-linter/super-linter:slim-v7.1.0"`. Pin to ghcr.io/super-linter/super-linter@sha256:<digest> # slim-v7.1.0.

Locations:

- `action.yml:7`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image to docker://ghcr.io/super-linter/super-linter:slim-v7.1.0@sha256:7dc9a88c0e8373ce71cb066eff788bac209a93eb005dffe36782ce84edc23acd, keeping the docker:// scheme and the inline tag.

