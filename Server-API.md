## Tasks

#### `api/tasks/get-ids`

Return an object with a list of IDs of all tasks, e.g. `{"ids": [1, 2, 3]}`.

======

#### `api/tasks/get-task/{taskId}`

Returns task with given `taskId`. Example of returned task:

```json
{
  "task-id": 1,
  "title": "Three steps forward",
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

```json
{
  "task-instance-id": 1,
  "task" : {
    "task-id": 1,
    "title": "Three steps forward",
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
  },
  "instructions":[
    "Some instructions"
  ]
}
```
======

#### `api/practice/task/{taskId}`

Returns specific task for user in the current session.
It's similar to `api/practice/next-task/` except that it returns requested task, not a task chosen by the system.
It's also similar to `api/tasks/get-task/{taskId}`, but adds user-specific informations, such as task instance ID and instructions.

```json
{
  "task-instance-id": "int",
  "task" : "task object",
  "instructions": "list of instructions"
}
```

======

#### `api/practice/attempt-report`

Posts results for a single attempt of the user in the current session.

Data format:
```json
{
  "task-instance-id": "int",
  "attempt": "int, counted from 1",
  "solved": "bool",
  "given-up": "bool",
  "time": "int, number of seconds",
  "flow-report":  "0=unknown, 1=very_difficult, 2=difficult, 3=just_right, 4=easy"
}
```

Example:
```json
{
  "task-instance-id": 1,
  "attempt": 5,
  "solved": true,
  "given-up": false,
  "time": 23456,
  "flow-report": 2
}
```



======

## Feedback

#### `api/feedback/add`

POST params:
* text
* email

Result
* success
* error-message (if success is False)
