# speckit-plane

A lightweight way to track [Spec Kit](https://github.com/github/spec-kit) work on a [Plane](https://plane.so) board, without letting the board get in the way of development.

> **Status:** the method is defined; the tool is under development. The commands below describe the planned behavior.

## Why

Spec Kit keeps specs, plans and tasks in the Git repository, which works well for developers and AI agents. People who manage the work need a board that shows what is planned, who is doing what, and how far each item has progressed. speckit-plane keeps a Plane project in step with the repository, so nobody has to update the board by hand.

## How it works

- **Git is the source of truth.** Plane only mirrors the repository and can be rebuilt from it at any time.
- **One-way sync.** The tool writes structure, names and progress to Plane. People use Plane for assignees, priorities, cycles, dates, comments and subtasks.
- **Local IDs.** Each Plane item is linked to its repository ID through `external_id`. Plane's own ticket numbers are only for display.
- **Never blocks work.** When Plane is down, a sync prints a single notice and the work continues. The next sync fills in whatever was missed.

## Mapping

| Agile | Repository | Plane CE |
| --- | --- | --- |
| Epic | row in `.plane/plane-backlog.md` | Module |
| Story | one Spec | top-level work item |
| Task | one line in `tasks.md` | sub-issue |
| Subtask | none | maintained by people in Plane |

## Components

- **CLI** with five commands: `init`, `check`, `sync`, `report`, `mine`
- **Spec Kit extension** that syncs after each Spec Kit command
- **Agent skill** that syncs after each phase and at close-out

## Adopting it in a project

1. Install the CLI once per machine.
2. Run `init` in the repository and fill in `.plane/config.yaml`.
3. Run `check`, then `sync --all`.

Plane is opt-in per project. Repositories that do not use it are not affected.

## Documentation

- [Method](docs/method.md): rules, data model, states and sync behavior
- [Manual](docs/manual.md): setup, roles, daily workflow, commands and troubleshooting

## Requirements

- Plane Community Edition, self-hosted (supported versions will be declared once integration tests are in place)
- Spec Kit
- Python 3 (standard library only) and [uv](https://docs.astral.sh/uv/)

## License

[Apache License 2.0](LICENSE)
