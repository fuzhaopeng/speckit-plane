# Method: tracking Spec Kit work in Plane

Version 1.0 (2026-12-14). Applies to any Spec Kit repository that opts into Plane. For setup and daily use, see the [manual](manual.md).

## 1. Scope

- Plane is an **opt-in** tracking board, chosen per project. Projects that do not use it are not affected.
- Work starts from a conversation (chat, issue or meeting); Spec Kit then produces specs, plans and tasks in the repository. **Git is the single source of truth and Plane is a projection of it**, which can be rebuilt from the repository at any time.
- Plane is not a prerequisite for development and not an approval mechanism. Approvals follow each project's own process.

## 2. Principles

1. The repository is the only source. Data flows one way, from the repository to Plane.
2. Every field has exactly one writer (see section 5).
3. Local IDs are the keys: `external_source` plus `external_id` link each Plane item to the repository. Plane sequence numbers are for display only; they are never used for linking and never written back.
4. Sync is convergence: compare both sides and fill the gaps. It is safe to run repeatedly.
5. **Plane failures never interrupt work.** They do not stop Spec Kit from creating specs and tasks, and they do not stop implementation (see section 7.2).
6. A sync from a working branch only moves states forward. Only a full sync from the integration branch may move them back.

## 3. Hierarchy

| Agile level | Repository | Plane CE | Driven by |
| --- | --- | --- | --- |
| Theme (domain) | domain column of an Epic in `plane-backlog.md` | label `domain:<value>` | people |
| Epic | a row in `plane-backlog.md` | Module (CE has no native Epic) | people; defined in the repository |
| Story | one Spec, or a non-spec row in `plane-backlog.md` | top-level work item, normally in one Module | Spec Kit / people |
| Task | a line in `tasks.md` | sub-issue whose `parent` is the Story, in the same Module | Spec Kit |
| Subtask | none | child of a Task, maintained by people (collaboration) | people |
| Acceptance slice | the label slot of a task line (Spec Kit's `[US1]` recommended) | label | Spec Kit |

Spec Kit covers the Story and Task levels. Epic planning, priorities, cycles, assignment and subtasks are maintained by people in Plane. Epic definitions are the exception: they live in the repository so that Plane can be rebuilt.

## 4. Repository conventions

### 4.1 The `.plane/` directory

```text
.plane/
├── config.yaml          project settings; committed; no secrets; has the enabled switch
├── local.yaml           personal settings such as the credential file path; git-ignored
└── plane-backlog.md     Epics and non-spec Stories; committed
```

- Configuration does not live in `.specify/`, because that directory is managed by the Specify CLI and rewritten on upgrades. Only the hook registration has to be in `.specify/extensions.yml`; `init` writes it.
- `plane-backlog.md` is **Plane-specific**. It holds only the Epics and non-spec Stories that should appear in Plane, in a fixed format parsed by the tool. A project's existing planning documents (TODO lists, milestones, backlogs) stay as they are; the tool does not read them.

### 4.2 `plane-backlog.md`

- Epic rows: ID, name, domain.
- Non-spec Story rows (spikes, drills, one-off operations and so on): ID, name, Epic, status.
- ID prefixes are configurable (default `Epic-` and `Story-`). IDs are unique within the repository, assigned in sequence and never reused.
- Spec-based Stories are not listed here; they are discovered from `specs/`.

### 4.3 Spec header

```markdown
**Status**: Completed (deployed in release 1.4)
**Epic**: Epic-03
```

- Only the English keys `**Status**:` and `**Epic**:` are read.
- The first word of Status must be one of `Draft`, `Approved`, `Implemented`, `Completed` or `Cancelled`. Free text may follow.
- Zero or one Epic. The domain is not written in the spec; it comes from the Epic.

### 4.4 `tasks.md`

- Both `- [ ] T001 ...` and `- [ ] [T001] ...` are recognized.
- Once the task list is confirmed, **task IDs are frozen**: append only, never renumber.
- A cancelled task keeps its ID: `- [x] T005 [Cancelled] ...`.
- Checkbox lines without an ID are not synced and are reported as errors by `check` and `sync`.
- A spec without `tasks.md` becomes a Story without children.

## 5. Plane mapping and field ownership

| Object | Plane | `external_id` | Name | Labels |
| --- | --- | --- | --- | --- |
| Epic | Module | Epic ID | `[Epic-03] Name` | `domain:<value>` |
| Spec-based Story | top-level work item | spec directory name | `[028-example] Title` | `type:spec` |
| Non-spec Story | top-level work item | Story ID | `[Story-0012] Title` | `type:story` |
| Task | sub-issue | `<spec directory>#T001` | `[T001] Description` | `type:task`, slot label |

- `external_source` is `speckit:<repository name>`. **One repository maps to one Plane project.**
- Plane gives every Story and Task its own UUID and a project sequence number (for example `PROJ-127`), assigned in the order items are synced; Stories and Tasks share one sequence. These numbers are only displayed: `mine` and `report` show both IDs, for example `028-example#T003  PROJ-127  Todo`.
- Filtering a Module by `type:spec` counts delivered Stories without being dominated by the number of Tasks.

| Fields | Writer |
| --- | --- |
| ID, name, description (summary and file links), parent, Module, labels, state derived from the repository | the repository (sync tool) |
| assignee, priority, cycle, dates, comments, subtasks, Module lead and dates | people, in Plane |

## 6. States

The tool creates six states in the Plane project: Backlog, Todo, In Progress, In Review, Done, Cancelled.

**Spec-based Story** (first match wins):

1. Status `Cancelled` → Cancelled; Status `Completed` → Done
2. all tasks checked (cancelled tasks excluded) → In Review
3. some tasks checked → In Progress
4. no tasks checked, or no tasks → Todo

- Syncing starts right after `/speckit-specify`; Draft and Approved show as Todo. An abandoned spec sets its Status to `Cancelled`.
- Done comes only from `Completed`, which the owner sets at close-out. If tasks are still unchecked at that point, they stay Todo and a warning is printed; the tool never checks them on anyone's behalf.

**Non-spec Story**: taken from the Status column of `plane-backlog.md`.

**Task**: checked → Done; `[Cancelled]` → Cancelled; otherwise Todo. An assignee may move a Todo task to In Progress in Plane; sync treats the two as equivalent and does not revert it.

## 7. Sync

### 7.1 When

| Moment | How |
| --- | --- |
| end of each Spec Kit command (specify, clarify, plan, tasks, implement) | `after_*` hook syncs the current spec |
| each completed phase during implementation | the skill syncs the current spec |
| close-out | the skill runs a full sync from the integration branch |
| before a review | participants run `sync` themselves |

- A board that lags by minutes or hours is acceptable; the moments above catch it up. There is no per-task real-time push and no background service. Git hooks and scheduled reconciliation are optional.
- Order: Module → Story → Task. A create that returns HTTP 409 means the item already exists; the existing `id` is used.
- Only repository-owned fields are written. Items that exist in Plane but not in the repository are reported, never deleted.
- Working branches move states forward only; a full sync from the integration branch may move them back (rework, cancellation).
- HTTP 429 is retried with backoff. Output lists created, updated, skipped and differing items.

### 7.2 Never interrupting work

| Measure | Effect |
| --- | --- |
| only `after_*` hooks are registered, never `before_*` | specs and tasks already exist when sync runs; a failure cannot block their creation |
| the hook and the CLI always exit with code 0 | agents never treat a sync failure as a failed command |
| 5-second connect timeout and 60-second total limit per sync (configurable) | an unreachable Plane is skipped within seconds |
| a failure prints one line: "Plane sync incomplete: reason; the next sync will catch up" | the skill relays it and work continues; no pending marker is kept |
| `check` errors only skip the affected objects | development and other objects are unaffected |
| `enabled: false` | hooks and skill do nothing except print one line |

## 8. Offline and conflicts

- **Offline**: run `sync` once Plane is back. Plane timestamps reflect sync time; Git holds the real history.
- **Conflicts**: repository-owned fields are overwritten from the repository and listed; Plane-owned fields are never touched; duplicates and deleted items are reported for people to resolve.
- **Several people or agents**: one person confirms the task list of a spec first; rare conflicts are aligned by the full sync at close-out.
- **Plane-only data** (assignments, comments, cycles, subtasks) is protected by Plane's own backups.

## 9. Assignment and collaboration

- Every spec has one owner, who is the assignee of its Story.
- Task assignees are set in Plane, optionally in bulk by slot label.
- Everyone uses their own API key; `mine` uses `/users/me` to list "my tasks".
- Collaboration (deployment, verification, sign-off): people create subtasks under a task, and each collaborator updates their own subtask. When all are done, the owner checks the parent task in Git. Sync never creates or changes subtasks.

## 10. Tool

| Component | Notes |
| --- | --- |
| CLI | Python standard library, installed globally with `uv tool install`; all logic lives here |
| Spec Kit extension | shipped with the CLI; `init` registers it in the project; `after_*` hooks only |
| Skill | thin wrapper generated by `init`; only describes when to call the CLI; carries the tool version; regenerated on upgrade |
| Test environment | the tool repository ships an example project and a disposable Plane (Docker Compose, pinned version); supported Plane versions are declared and unverified versions only produce a warning |

| Command | Purpose |
| --- | --- |
| `init` | create `.plane/`, register the Spec Kit extension, generate the skill, create states and labels in Plane |
| `check` | check local files only, offline: Status values, task IDs, Epic references, duplicate IDs |
| `sync` | sync the current spec, or everything with `--all`; `--dry-run` shows the planned changes |
| `report` | read-only comparison of the repository and Plane |
| `mine` | list the tasks assigned to me |

Example `config.yaml`:

```yaml
enabled: true
plane:
  url: https://plane.example.com
  workspace: my-workspace
  project: PROJ
external_source: speckit:example-repo
integration_branch: main
specs_dir: specs
id_prefix:
  epic: Epic-
  story: Story-
timeout:
  connect_seconds: 5
  total_seconds: 60
```

Credentials are read from the `PLANE_API_KEY` environment variable, or else from the file named in `local.yaml`. They are never committed; record which environment and endpoint each credential belongs to. A local Plane and a shared Plane differ only in configuration.

## 11. Adopting a project

Prerequisite: the CLI is installed (once per machine).

1. Create an empty project in Plane and get your own API key.
2. Run `init` in the repository, fill in `.plane/config.yaml`, and set up credentials.
3. Add Epics to `plane-backlog.md` (it may start empty).
4. Tidy existing specs (header Status and Epic, task IDs) and run `check` until it reports no errors; commit according to the project's rules.
5. Run `sync --all --dry-run` and review the objects to be created.
6. Run `sync --all`, then verify counts and states.
7. Run it once more: it must make zero changes.

After that, no extra steps are needed: hooks and the skill sync as described in section 7. Step-by-step instructions, roles and commands are in the [manual](manual.md). This method is maintained in the tool repository and is not copied into projects.

## 12. Example configurations

| Repository style | `integration_branch` |
| --- | --- |
| feature branches merged into `main` | `main` |
| environment branches, where `test` is the first integration point | `test` |

All other rules are the same.

## 13. Out of scope

UUIDs or sync baselines, event replay, databases or background services, two-way sync, writes through MCP, automatic deletion, per-task real-time push.
