# Codex Delivery Skills

Reusable Codex skills for scoped engineering delivery, Luna orchestration, and taking GitHub pull requests through review and CI to a green state.

## Included skills

- `linear-atomic-delivery`: delivers Linear-tracked work as small, reviewable, validated slices.
- `luna-orchestrated-delivery`: coordinates bounded implementation by Luna workers with primary-agent review and verification.
- `gh-pr-green-loop`: drives an existing pull request through in-scope review feedback and required CI checks.

## Installation

Copy a skill directory into your Codex skills directory:

```sh
cp -R linear-atomic-delivery "$CODEX_HOME/skills/"
```

Each directory contains its skill instructions and Codex agent metadata.

