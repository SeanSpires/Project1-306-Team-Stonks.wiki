#### Schedule Methods

This is the class for Schedule objects. It represents a schedule that the `Scheduler` class will use to perform its optimisation on.

**Linked HashMap**
1. `tasks` - A combination of a hash table and linked list, linked list of tasks for the scheduler to sort.

| Method | Purpose |
| ------- | ----------- |
| LinkedHashMap<Task, Integer> **getTasks()** | Returns the linked hash map `tasks`. |
|void **setTasks(LinkedHashMap<Task, Integer> tasks)**|Takes an input of `LinkedHashMap` and this is set to the field `tasks`.|
|void **addTask(Task task, int startTime)**|Adds a `Task` object, together with its start time into the linked hash map `tasks`. This allows for the Scheduler to easily populate a schedule's hash table of tasks.|
|boolean **isComplete(List<Task> allTasks)**|Checks if the input list of tasks is completed. Returns `true` if input list is not contained in the `tasks` LinkedHashMap of Schedule, otherwise, return `false`. 