# Lightweight development gate

Small MarcoPolo development environment for catching mechanical mistakes before Codex review without creating a package-manager or plugin tree on persistent storage.

## Shape

```text
/workspace/.local/theseus-dev/bin/
  micro
  ruff
  shellcheck
  shfmt
```

The installed toolset is four standalone executables. Download archives are staged in `/tmp`, verified against pinned SHA-256 digests, and discarded after installation.

No `node_modules`, Python virtualenv, Docker image, plugin manager, or language-server farm is created.

## Bootstrap

```sh
tools/dev/bootstrap.sh
tools/dev/bootstrap.sh --check
```

Pinned versions:

- Micro 2.0.15 static
- Ruff 0.17.6
- ShellCheck 0.11.0
- shfmt 3.14.0

For a shared installation on exe.dev, use the existing kit and update only Ruff:

```sh
THESEUS_DEV_BIN="$HOME/.local/theseus-dev/bin" tools/dev/bootstrap.sh --ruff-only
THESEUS_DEV_BIN="$HOME/.local/theseus-dev/bin" tools/dev/bootstrap.sh --check
```

The targeted mode returns without downloading when the pinned version is already present. Otherwise it verifies the official archive and version before replacing only Ruff. Existing project-specific locked toolchains are unaffected. For non-login shell calls use the absolute binary path.

## Edit

```sh
tools/dev/edit path/to/file
```

`edit` places Micro's configuration and backups under `/tmp/theseus-dev-cache/micro` by default so editor churn does not become persistent-workspace churn. Override `MICRO_CONFIG_HOME` explicitly if persistent editor preferences are actually wanted.

No third-party Micro plugins are installed by this route. Micro's built-in linter is reconfigured at launch through a one-file `/tmp` `init.lua`: Python uses Ruff `E9,F63,F7,F82`, shell uses ShellCheck at `warning` severity or higher with the known legacy-only `SC1090`/`SC1007` noise excluded, and shfmt is kept out of on-save diagnostics so formatting stays deterministic and explicit in `tools/dev/check`.

## Pre-Codex check

```sh
tools/dev/check
```

Default mode checks files changed from `origin/main` plus staged, unstaged, and untracked files. For deliberate whole-repository debt inspection:

```sh
tools/dev/check --all
```

The default gate is intentionally conservative:

- Python: Ruff `E9,F63,F7,F82`, Ruff format check, and `py_compile`;
- shell: ShellCheck at `warning` severity or higher with `SC1090`/`SC1007` excluded; shfmt is strict for new/previously clean files and skips pre-existing legacy shfmt debt in changed-file mode;
- JSON: `jq empty`;
- all changes: `git diff --check`;
- repository acceptance: Python tests, Python bootstrap acceptance, wiki-push acceptance.

Ruff cache lives under `/tmp/theseus-dev-cache/ruff`.

The gate intentionally does **not** treat stylistic or semantic heuristics as security failures. More opinionated rules can be evaluated later from measured signal rather than enabled wholesale.


## Canonical QA contract

`tools/dev/check` is the **canonical first local QA gate** for this repository.
Run it before composing bespoke pre-review checks.

Default invocation:

    tools/dev/check

Use `tools/dev/check --all` only for deliberate whole-repository debt inspection.

For ordinary development feedback, the gate intentionally includes committed,
staged, unstaged, and untracked changed files. When a result is used as durable
acceptance evidence for a Git revision, run it from a clean worktree on that
exact revision. If a clean worktree is not possible, record a reproducible
identity for the complete tested content instead of attributing the result to
HEAD alone.

The local endpoint establishes deterministic repository checks only. Separate
network/runtime witnesses are still required when a claim depends on GitHub,
MarcoPolo control-plane behavior, MCP/provider state, or other external
surfaces. Project metadata is remote coordination state and is not established
by this local gate.

`QA PASS` does not by itself authorize issue closure, migration, PR merge,
release, Project mutation, or any other lifecycle transition. Permission comes from
current user intent / established workflow; QA only proves the checks it actually ran.

If required Codex review is explicitly refused because the code-review quota is
exhausted, record `CODEX_REVIEW_BLOCKED_QUOTA`. The local QA result remains valid
for the revision it tested, but it does not satisfy or replace the missing
independent-review gate. Continue only non-promotional work that does not depend
on that review outcome until the review can be reprobed or the acceptance policy
is explicitly changed by authorized current intent.
