# AGENTS.md

Rust CLI that generates project-local opencode agent files (architect personas)
and launches/orchestrates opencode. No application runtime beyond the binary.

## Commands (run inside the Nix dev shell)

A `flake.nix` is present — always wrap toolchain commands:

```bash
nix develop . --command cargo build
nix develop . --command cargo test
nix develop . --command cargo clippy --all-targets
nix develop . --command cargo fmt
nix develop . --command cargo tarpaulin        # coverage (cargo-tarpaulin is in the dev shell)
```

- Run one test: `nix develop . --command cargo test <test_name>`
- Edition is **2024**.
- `nix build .` builds for the host only (no cross-compilation).

## Architecture (how it's wired)

Single binary, modules under `src/`:
- `cli.rs` — clap derive `Cli`; all flag conflict/requires rules live here.
- `prompts.rs` — `ArchitectType` (principal/design/complexity/security) + `DebateRole::Moderator`. Holds agent names, descriptions, default models.
- `agent.rs` — `generate_agent_content`: builds the agent `.md` (YAML frontmatter + embedded prompt) for single-agent modes (ReadOnly/Full/Review).
- `debate_agent.rs` — generates per-round debate agent files (round1/round2/moderator), injecting peer reports inline.
- `debate.rs` — orchestrates the `--debate` pipeline (round1 → round2 → synthesis).
- `launcher.rs` — writes agent files, `--clean` logic, and **execs** opencode (process replacement).
- `error.rs` — `AppError` (thiserror). All fallible ops return `Result<_, AppError>`.

Flow: `main.rs` parses CLI → generates agent `.md` into `.opencode/agents/` → `launch_opencode` replaces the process with `opencode --agent <name>` (single mode) OR `run_debate` spawns `opencode run` subprocesses (debate mode).

## Non-obvious facts

- **Prompts are embedded at compile time** via `include_str!` from `prompts/system/*.md` and `prompts/debate/*.md`. Editing a prompt requires a rebuild to take effect.
- **Adding/renaming a prompt file requires updating `flake.nix`**: the Nix build `fileset` only includes `Cargo.toml`, `Cargo.lock`, `src`, and `prompts`. A new top-level file used by the build must be added there or the Nix build breaks (cargo build still works).
- **Permission frontmatter YAML is generated as hand-built format strings** in `agent.rs` and `debate_agent.rs`. Many unit tests assert exact substrings (e.g. `"git log*": allow`, `edit: deny`, `webfetch: ask`). Changing the YAML shape means updating those string-match tests.
- **Tests do not need a live opencode binary.** Subprocess spawning is abstracted behind the `ProcessRunner` trait (`debate.rs`); tests use `MockRunner`/`NoOpRunner`/`FailRunner`. `RealRunner` and the exec/launch paths are excluded from coverage via `#[cfg(not(tarpaulin_include))]`.
- Integration tests (`tests/integration.rs`) run the compiled binary but only exercise non-launching paths (`--list`, `--dry-run`, `--clean`).
- `launcher.rs` uses `std::os::unix::process::CommandExt::exec()` — **Unix-only**.
- `opencode` itself is NOT a Nix dependency; it must be on `PATH` at runtime (checked via `check_opencode_in_path`).

## Adding a new architect persona

Touch all of: `ArchitectType` enum + every `match` in `prompts.rs` (`prompt`, `agent_name`, `description`, `default_model`, `all`), add `prompts/system/<name>.md`, and fix tests asserting `all().len() == 4`.

## Conventions

- Errors: add a variant to `AppError`; never panic in library code (entry-point `expect` in `main.rs` is the only sanctioned exception, guarded by clap's `required_unless_present`).
- Each generated `arch-*.md` is overwritten every run and is gitignored (`.opencode/agents/arch-*.md`).
