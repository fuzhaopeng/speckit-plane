# Manual: setup and daily use

Version 1.0 (2026-12-14). Use together with the [method](method.md), which defines the rules. The tool is under development; the commands below describe the planned behavior.

## 1. Roles

| Role | Responsibilities | Mainly in |
| --- | --- | --- |
| Administrator | creates the Plane project, grants access, backs up Plane | Plane |
| Planner | maintains Epics in `plane-backlog.md`; sets Module leads, dates, cycles and priorities | repository, Plane |
| Spec owner | runs Spec Kit; assigns tasks in Plane; sets Status and runs the full sync at close-out | repository, Plane |
| Assignee | views their own tasks, implements them and checks them off in `tasks.md` | repository |
| Collaborator | updates the subtasks assigned to them (deployment, verification, sign-off and so on) | Plane |

One person may hold several roles.

## 2. One-time setup

### 2.1 Each machine

1. Install the CLI: `uv tool install speckit-plane`.
2. Create your own API key in your Plane profile settings.
3. Provide the credential in one of two ways:
   - the environment variable `PLANE_API_KEY`;
   - a credential file outside the repository, referenced from the project's `.plane/local.yaml`. Note which environment and endpoint the credential belongs to.
4. In a project that is already set up, run `speckit-plane mine`. If it lists results (possibly none), the connection and credential work.

### 2.2 Each project (once)

| Step | Action | Done when |
| --- | --- | --- |
| 1 | The administrator creates an empty Plane project and grants access to the members | the project is visible |
| 2 | Run `speckit-plane init` at the repository root | `.plane/` exists; `after_*` hooks are registered in `.specify/extensions.yml`; the skill is generated; Plane has the six states and the base labels |
| 3 | Fill in `.plane/config.yaml` (Plane URL, workspace, project, integration branch and so on); make sure `.plane/local.yaml` is git-ignored | configuration is complete |
| 4 | Add Epics to `.plane/plane-backlog.md` (it may start empty) | format as in section 5.3 |
| 5 | Tidy existing specs (header Status and Epic, task IDs) and run `speckit-plane check` | no errors |
| 6 | Commit `.plane/`, the skill, the extension registration and the tidy-up according to the project's rules | merged into the integration branch |
| 7 | On the integration branch, run `speckit-plane sync --all --dry-run` and review the Modules, Stories and Tasks to be created | counts and content are as expected |
| 8 | Run `speckit-plane sync --all` | no failures in the output |
| 9 | Run `speckit-plane report`, then `sync --all` once more | report shows no differences; the second sync makes zero changes |

After setup, hooks and the skill keep the board in step; no extra steps are needed.

## 3. Daily workflow

| Moment | Who | What to do | Result in Plane |
| --- | --- | --- | --- |
| Plan an Epic | planner | add or change an Epic row in `plane-backlog.md` and commit | the next sync creates or updates the Module; lead and dates are set in Plane |
| Discuss a need | anyone | discuss it in chat, an issue or a meeting | nothing |
| Create a spec | spec owner | `/speckit-specify`; write the Epic in the header | the hook syncs; a Story appears (Todo) in its Module |
| Clarify and design | spec owner | `/speckit-clarify`, `/speckit-plan` | the hook syncs; description and links are updated |
| Break down tasks | spec owner | `/speckit-tasks`; once confirmed, task IDs are frozen | the hook syncs; all tasks appear (Todo, unassigned) |
| Assign | spec owner | set assignees for the Story and its tasks in Plane, in bulk by label if useful | Plane only |
| Implement | assignee | `speckit-plane mine` to see your tasks; implement and check them off; the skill syncs after each phase | tasks become Done; the Story becomes In Progress |
| Collaborate | spec owner, collaborators | the owner creates subtasks under a task and assigns them; collaborators update them in Plane; when all are done the owner checks the parent task in Git | subtasks exist only in Plane; the parent task becomes Done on the next sync |
| Before a review | all participants | run `speckit-plane sync` | the board catches up |
| Close out | spec owner | set Status to `Completed` according to the project's definition of done; on the integration branch run `sync --all` and `report` | the Story becomes Done; report shows no differences |
| Abandon | spec owner | set Status to `Cancelled`; mark single tasks `[Cancelled]` | the items become Cancelled; nothing is deleted |
| Non-spec work | owner | add a Story row to `plane-backlog.md` and keep its Status column current | a top-level work item appears and follows that column |

When Plane is unavailable, everything on the repository side continues as usual; only the board stops updating for a while.

## 4. Command reference

| Command | Purpose | Network | Common options |
| --- | --- | --- | --- |
| `speckit-plane init` | set up a project; after an upgrade, run again to refresh the skill and the extension registration (never overwrites `config.yaml` or `plane-backlog.md`) | yes (creates states and labels) | |
| `speckit-plane check` | check local files: Status values, task IDs, Epic references, duplicate IDs | no | |
| `speckit-plane sync` | sync the current spec | yes | `--all` for everything; `--dry-run` to show planned changes only |
| `speckit-plane report` | read-only comparison of the repository and Plane | yes | |
| `speckit-plane mine` | list the tasks assigned to me with local ID, Plane number and state | yes | |

Every command exits with code 0. Anything that needs attention is printed as an error, a warning, or "Plane sync incomplete".

## 5. Writing conventions

### 5.1 Spec header

```markdown
**Status**: Approved
**Epic**: Epic-03
```

The first word of Status is one of `Draft`, `Approved`, `Implemented`, `Completed`, `Cancelled`; free text may follow. Zero or one Epic.

### 5.2 `tasks.md`

```markdown
- [ ] T001 [US1] Write the configuration template
- [x] T002 [US1] Add integration tests
- [x] T003 [Cancelled] Migration script, no longer needed
- [ ] T004 [US2] Update the operations guide
```

- `T001` and `[T001]` both work.
- Once confirmed, only append new IDs; never renumber or reuse.

### 5.3 `.plane/plane-backlog.md`

```markdown
## Epics

| ID | Name | Domain |
| --- | --- | --- |
| Epic-01 | Reliable artifact supply | artifact |

## Stories

| ID | Name | Epic | Status |
| --- | --- | --- | --- |
| Story-0001 | Backup restore drill | Epic-01 | Todo |
```

- Only Epics and non-spec Stories that should appear in Plane.
- Story Status uses Plane state names: `Backlog`, `Todo`, `In Progress`, `In Review`, `Done`, `Cancelled`.
- IDs are assigned in sequence and never reused.

## 6. Troubleshooting

| Symptom | Meaning | What to do |
| --- | --- | --- |
| "Plane sync incomplete: ..." | Plane unreachable, timed out, credential invalid, or rate-limited | keep working and run `sync` later; renew the credential if it is invalid |
| `check` reports errors | local files do not follow the conventions; those objects are not synced | fix the files as indicated |
| warning: Completed but unchecked tasks | the spec is done but some task records were not updated | review, then check them off or mark them `[Cancelled]` |
| a title or state you changed in Plane was reverted | that field is owned by the repository | change it in the repository |
| `report`: item in Plane but not in the repository | created by hand in Plane, or the spec was removed from the repository | decide and handle it in Plane; the tool never deletes |
| `report`: duplicate items | the same item was created twice concurrently | delete the extra item in Plane |
| moving to a new Plane instance | the new instance is empty | create a project, update the configuration, run `sync --all`; migrate assignments, comments, cycles and subtasks from a backup of the old instance |

## 7. Disable, remove, upgrade

- **Pause**: set `enabled: false` in `.plane/config.yaml` and commit. Hooks and the skill print one line and do nothing else.
- **Remove**: delete `.plane/`, unregister the Spec Kit extension, delete the generated skill. Data in Plane is kept.
- **Upgrade**: `uv tool upgrade speckit-plane`, then run `speckit-plane init` in each project to refresh the skill and the extension registration.

## 8. Do not

- Do not change repository-owned fields in Plane (title, description, parent, Module, state).
- Do not write Plane numbers into repository files.
- Do not renumber or reuse confirmed task IDs.
- Do not put credentials in `config.yaml`, and do not commit `local.yaml`.
- Do not treat a state or an assignment in Plane as an approval.
