# Contributing

`AGENTS.md` in the repo is the short version for coding agents. This page is the same rules, with the reasons behind them.

## Workflow

- Commit straight to `master`, with messages like `(type:) summary`: `(feat:)`, `(fix:)`, `(refactor:)`, `(cleanup:)`,
  `(docs:)`, `(chore:)`, `(config:)`.
- Before pushing: `cargo build`, `cargo clippy --lib --bins --tests -- -D warnings` (CI runs the same), and the
  on-board tests that cover what you changed.
- Run `cargo fmt`. `rustfmt.toml` keeps anything that fits in 100 columns on one line.

## Code conventions

- **Booleans read as a question** (`is_frame_valid`, `has_restarted`), and functions that wait say so (`wait_for_brain`).
- **One job per function**: a long one becomes a list of calls. Give each condition a name instead of chaining them in
  one `if`, and name every number.
- **Tasks own their hardware and data.** They talk only through `embassy_sync` channels or watches declared as statics
  in `main.rs`. No other globals.
- Each task module defines its own inbox (command enum, depth const, type aliases), and is spawned through
  `XxxTask::spawn(&spawner, ...)`.
- `board.rs` is the only place where pins are assigned.
- Drivers that bind interrupts (async I2C, for example) must be created on the core that uses them. For core 1, that means inside
  the closure in `main.rs`.
- Keep maths and protocol code free of HAL types, so it can be tested on its own.
- Log with `info!` / `warn!` / `debug!`, not `println!`. Don't log every tick: log when something changes
  (see the OTOS error handling).
- Comments only for the non-obvious *why*, as single-line `//`. A known limitation gets
  `// shortcut: <the limit>, <when to upgrade>`.

## Adding a Brain command

1. `brain_comm/protocol.rs`: add an `opcode` constant, a `Request` variant and its arm in `decode`, including argument checks
   (out-of-range values return `BadArgument`).
2. `brain_comm/communication.rs`: route it in `handle_frame` with `try_send` to the owning task's inbox.
3. Owning task: add the command to its inbox enum and handle it.
4. `tests/hil/protocol.rs`: a decode test (valid and invalid arguments) and a `handle_frame` routing test.
5. Wiki: add the opcode to [[BrainBoard SPI Protocol|BrainBoard-SPI-Protocol]] so the Brain team can implement it.

## Adding a task

1. New module `src/<name>.rs` + `src/<name>/`, with the task, its inbox type and `XxxTask::spawn`.
2. Give it its pins in `board.rs` (a field on `Board` or `BoardPeripherals`).
3. Declare its channel or watch as a static in `main.rs`, and pass the endpoints to `spawn`. If it crosses cores,
   use `CriticalSectionRawMutex`.
4. Spawn it on core 0, unless it's part of the control loop.
