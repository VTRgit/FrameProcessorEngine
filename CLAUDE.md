# FrameProcessorEngine

Public C++20 library (MIT). It runs user-defined tasks on every frame of one or more video
streams, in parallel, and delivers one synchronized, timestamped result per frame with bounded
latency. **Only that.** Read `README.md` and `docs/architecture.md` before touching anything.

## Public repo

This repository is public. Never commit anything from private VTRsoftware repositories, and never
name them or their plans: no models, no feature extraction, no application logic, no product docs.
Examples and tests use synthetic frames only.

## Language

**Everything in this repo is in English**: code, comments, docs, ADRs, OpenSpec artifacts and
change names, commit messages, branches, issues and PRs.

## Work by specs (OpenSpec)

Work in this repo is spec-driven, with OpenSpec (`brew install openspec`). **The spec comes before
the code.**

1. **Propose first, with OpenSpec's own commands.** OpenSpec is initialised in this repo
   (`openspec/`, and its Claude Code commands in `.claude/commands/opsx/`). Create the change
   with `/opsx:propose <id>-<slug>`; from a shell, `openspec new change <id>-<slug>`, then
   `openspec status --change <name>` and `openspec instructions <artifact> --change <name>` for
   each artifact. **Never make the change's folder or files by hand**: the commands apply the
   repo's schema and the rules of `openspec/config.yaml`. The artifacts are `proposal.md` (why,
   what changes, what does not), `design.md`, `tasks.md` and the spec deltas under `specs/`, with
   the acceptance written as scenarios. `openspec validate <name>` must pass. Commit the
   proposal on its own, before any code of the change.
2. **Stop and ask** before implementing if the change is complex, touches a rule of this file or
   the product line, or changes what a user sees or hears.
3. **Apply** with `/opsx:apply`: implement the tasks, with tests that cover the scenarios. Tick
   the tasks and add to the proposal what was found on applying it.
4. **Archive** with `/opsx:archive` (`openspec archive <name>`) when the change is done, so that
   `openspec/specs/` describes the repo as it is. A task that needs a device in the hand or the
   owner's ear does not block the archive: it moves to `docs/owed-checks.md`.

If `openspec list` finds no root here, or `.claude/commands/opsx/` is missing, the set-up is
broken: `openspec init --tools claude` (and `openspec update` after upgrading the CLI).

**The exception is a minor fix**, which does not need that much machinery: a typo, a comment, a
one-line correction, a touch-up of docs or configuration, a dependency bump with no change of
behaviour. That is just a commit. When in doubt it is not minor: anything that adds or changes
behaviour, a public interface, a document format or a stored reference goes by spec.

## Commands

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DFPE_WARNINGS_AS_ERRORS=ON
cmake --build build && ctest --test-dir build --output-on-failure
cmake -S . -B build-asan -DFPE_SANITIZE=ON && cmake --build build-asan && ctest --test-dir build-asan
cmake -S . -B build-tsan -DFPE_TSAN=ON && cmake --build build-tsan && ctest --test-dir build-tsan
```

(Available once F0 is applied.)

## Rules (non-negotiable)

1. No allocation, free, blocking lock, I/O or logging on the frame path after `start()`. A test checks it.
2. The engine never copies pixels: preallocated slots or external buffers referenced by handle.
3. Latest frame wins: no unbounded queues; dropped frames are counted, never hidden.
4. The core knows no platforms; capture adapters live in `platform/`.
5. Offline mode is deterministic and drops nothing.
6. Every change goes through an OpenSpec change in `openspec/changes/` (see "Work by specs" above; a minor fix is the exception), named after its backlog ID in `docs/BACKLOG.md`. Every behaviour change has its test. New design decisions → an ADR in `docs/adr/`.
