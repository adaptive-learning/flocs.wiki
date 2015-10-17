## Tasks

#### `api/tasks/get-ids`

Return an object with a list of IDs of all tasks, e.g. `{"ids": [1, 2, 3]}`.

======

#### `api/tasks/get-task/{taskId}`

Returns task with given `taskId`. Example of returned task:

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
    "toolbox":  ["maze_move_forward", "maze_turn_left", "maze_turn_right"]
  }
}
```

======

## Practice

#### `api/practice/next-task`

Returns next task for user in the current session.

======

#### `api/practice/task-result`

Posts results for a task done by the user in the current session.