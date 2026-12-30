# Changelog

What changed in the workflow pack, release by release. Earlier releases (1.0.0 to 1.0.2) are described in their GitHub
releases. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.4.0] - not yet released

> **Needs base 1.5.0 and Bonsai 1.3.0.** The pack format has no field for needing another pack or a Bonsai version
> (`needs` holds only `claude_code`), so the need is stated here and in README.md. Take Bonsai first, then base, then
> this pack.

### Changed
- **Several tasks run at once.** `orchestrate` says how, in place of "one task runs at a time": one brief, one task, one
  builder, one branch and worktree each; an agent never changes task; the orchestrator's own session gets no protected
  file while several run, and it alone changes a task's `bonsai.allows`. `lanes` follows.
- **A briefed agent's task is its brief's** (`session-start`), never what `bonsai status --active` says.
- **Splitting a plan into stages** (`plan`): how to tell which can run side by side, and what a stacked branch's task
  must allow.
- **A person's stop** reaches an agent by its brief or by its own task (`orchestrate`).
- **Each builder's worktree is made and named for it** (`orchestrate`, `builder`, `session-start`): the task is
  committed first, the brief gives the worktree's full path, and a climb from any other folder names it with `--root`
  (`verification-ladder`, `lenses`).
- **Who writes a plan's or a one-pager's approval** (`orchestrate`): no Bonsai command moves the pack's own document
  kinds, so the orchestrator edits the line on the person's word.
- **The README** links and moves the pack with `bonsai init`, `bonsai pack add` and `bonsai pack set`, in place of hand
  edits of `bonsai.yaml`; says how several tasks run at once; and lists in one table what each release needs.

### Release
- The pack is at version 1.4.0, and its CI checks with Bonsai 1.3.0's `bonsai` (`BONSAI_VERSION`, its archives
  pinned by SHA-256).

## [1.3.0] - 2026-12-25

> **Needs base 1.4.0, and still Bonsai 1.2.0.** The pack format has no field for needing another pack or a Bonsai
> version (`needs` holds only `claude_code`), so the need is stated here and in README.md. Take Bonsai first, then base,
> then this pack.

### Changed
- **Work is held to the comment standard, `base:code-comments`.** The builder opens it before its first edit to code and
  reads its own comments against it before each climb. The tests and correctness lens fails a comment the diff adds or
  changes that breaks it, each line named with its rule; a comment the diff did not touch, in code it did not touch, is
  never a finding. Where no verifier is called, the orchestrator makes the same read and sends breaches back before
  landing.
- **The verifier's role and `reward-hacking-guards`** say the standard is a rule to check, not an opinion.

### Release
- The pack is at version 1.3.0; its CI still checks with Bonsai 1.2.0's `bonsai`.

## [1.2.0] - 2026-12-22

> **Needs base 1.3.0 and Bonsai 1.2.0.** The pack format has no field for needing another pack or a Bonsai version
> (`needs` holds only `claude_code`), so the need is stated here and in README.md. Take Bonsai first, then base, then
> this pack.

### Changed
- **Tasks move by command.** session-start, `orchestrate`, `verification-ladder`, `producer` and the README name
  `bonsai task move` and `bonsai task lane` in place of editing a task's status line, which Bonsai 1.2.0's guard refuses.
  A new task file starts at `todo`. A person's move given in chat is the orchestrator's to apply, with their words.
- **A person's stop.** `orchestrate` and `reporting` say what an agent does when refused `stopped` (`bonsai stop`), and
  that the orchestrator does not work round it.

### Release
- The pack is at version 1.2.0, and its CI checks with Bonsai 1.2.0's `bonsai` (`BONSAI_VERSION`, its archives
  pinned by SHA-256).

## [1.1.0] - 2026-11-24

> **Needs base 1.1.0 and Bonsai 1.1.0.** The pack format has no field for needing another pack or a Bonsai version
> (`needs` holds only `claude_code`), so the need is stated here and in README.md. Take Bonsai first, then base, then this
> pack (`bonsai pack set --all`).

### Changed
- **The pack no longer declares a `bugs` document kind.** Bugs are Bonsai's own documents from Bonsai 1.1.0: one file
  each (`bonsai.bug/1`), filed and moved with `bonsai bug`, and a bugs page generated from the files. The kind and its
  hand-kept register template are gone from `bonsai/pack.yaml`; a project on workflow 1.0.2 with Bonsai 1.1.0 still
  works (Bonsai sets the old declaration aside with the warning `kind-set-aside`).
- **`skills/bugs/SKILL.md` is a pointer to `base:bug`**, which holds the bug file's fields, every `bonsai bug`
  subcommand and the steps that move an old hand-kept register to bug files.
- **Every mention of `workflow:bugs` is rewritten:** the block names `bonsai bug` and `base:bug`; the `correct` skill
  reads bugs by `bonsai bug list`. The README counts five document kinds.

### Release
- The pack is at version 1.1.0, and its CI checks with Bonsai 1.1.0's `bonsai` (`BONSAI_VERSION`, its archives
  pinned by SHA-256).
