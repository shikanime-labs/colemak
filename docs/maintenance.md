# Maintenance

How this repo keeps its flake inputs current and its Nix sources formatted.

## Dependency updates

Renovate drives dependency upkeep from `.github/renovate.json`:

- Extends `config:best-practices` and `security:openssf-scorecard`.
- The `nix` manager is enabled: Renovate updates every direct flake input
  in `flake.lock`. Transitive pins — `crate2nix` inside `devenv`, for
  example — follow their upstream flakes, not this repository.

The config carries no `postUpgradeTasks` block. The Mend-hosted Renovate app
only runs post-upgrade commands that match its global allowlist, and
`nix fmt` is not on it, so the removed block never executed and every
Renovate PR reported `renovate/artifacts` = "Artifact file update failure"
(#66). A repository-level `allowedCommands` is likewise ignored — Renovate
reserves it for global configuration (#54).

## Formatting

Formatting is enforced locally and in CI, not by Renovate:

- The flake imports `devlib.flakeModule`, which wires `treefmt` and
  `git-hooks` pre-commit hooks by default when the `treefmt-nix` and
  `git-hooks` inputs are present. Committing in the devenv shell runs
  `nix fmt`-equivalent formatting through the pre-commit hook.
- CI (`.github/workflows/nix.yaml`) runs `nix flake check` on
  `x86_64-linux` and `aarch64-linux`, which evaluates the treefmt checks.

## Bot PR review policy

Bot-authored PRs — Renovate updates included — are led by the reviewer, not
the author. Per `AGENTS.md`, the bot author never acts on review comments,
so the reviewer applies the verdict at review time: merge clean PRs, fix or
close broken ones, instead of commenting and waiting.
