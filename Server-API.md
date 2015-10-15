## Tasks

* `api/tasks/get-ids`
   Return list of IDs of all tasks.

* `api/tasks/get-task/:taskId`
   Return task with given `taskId`. Example of returned task:

```json
{
  "id": 1,
  "maze-settings": {
    "grid": [
      [1, 1, 1, 1, 1, 1, 1, 1],
      [1, 1, 1, 1, 1, 1, 1, 1],
      [1, 1, 1, 1, 2, 1, 1, 1],
      [1, 1, 1, 1, 0, 1, 1, 1],
      [1, 0, 0, 0, 0, 1, 1, 1],
      [1, 1, 1, 1, 1, 1, 1, 1],
      [1, 1, 1, 1, 1, 1, 1, 1],
      [1, 1, 1, 1, 1, 1, 1, 1]],
    "hero": {
      "position": [1, 4],
      "direction": 0
    }
  },
  "workspace-settings": {
    "toolbox": "list of blocks names"
  }
}
```
## Practice

* `api/practice/next-task`

* `api/practice/task-result`