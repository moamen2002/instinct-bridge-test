# instinct-bridge-test

A public scratch repository for testing a simple file-based task exchange between an external AI assistant and Instinct. Nothing here is automated: files are placed and read by hand.

## How the exchange works

- **Inbox** - a task is placed in `tasks/inbox/` as a JSON file.
- **Outbox** - the result comes back in `tasks/outbox/` as a JSON file that carries the same `task_id`.

## Task file

A task lives in `tasks/inbox/<task_id>.json`:

```json
{
  "task_id": "test-001",
  "task": "what should be done",
  "status": "pending"
}
```

| Field | Meaning |
| --- | --- |
| `task_id` | Unique id of the task. The result repeats it. |
| `task` | The instruction to carry out. |
| `status` | `pending` while the task waits; the side handling it updates the status. |

## Result file

The result is written to `tasks/outbox/<task_id>.json` and repeats the `task_id` of the task it answers, so a result can always be matched to its task even if the files are moved around.

## Layout

```
tasks/
  inbox/    tasks waiting to be picked up
  outbox/   results
```

`.gitkeep` files are there only so git tracks the two empty folders.

## Scope

No personal data, no keys, no secrets, no automation, no scheduling.
