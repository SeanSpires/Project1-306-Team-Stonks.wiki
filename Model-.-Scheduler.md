#### Scheduler Methods

This is the class for Scheduler. It performs the scheduling on schedules by taking in a list of tasks and the current processor it is running on.

| Method | Purpose |
| ------- | ----------- |
| Schedule **createBasicSchedule(List<Task> tasks, int processor)** | Performs a basic scheduling and, currently,  produces a valid but non-optimal schedule.|
|List<Task> **getRootTasks(List<Task> tasks)**|Takes in an input List of `Task` objects. It iterates through the list of tasks and if a task does not have a parent task, it adds this into a list and returns that list once the iteration is over.|
|Node **createOptimalScheduleVisualised(List<Task> tasks, int numProc, MenuController controller)**| **ADD STUFF HERE**|
|Node **createOptimalSchedule(List<Task> tasks, int numProc)**|**ADD STUFF HERE**|
|boolean **containsParents(Node node, Task t)**|**ADD STUFF HERE**|
|int **calcMakeSpan(Node node)**|**ADD STUFF HERE**|
|long **calcLowerBound(Node node, int numProc)**|**ADD STUFF HERE**|
|long **calcUpperBound(Node node, int numProc)**|**ADD STUFF HERE**|
|Task **PickGreedyTask(Node node)**|**ADD STUFF HERE**|
|int **getStartTime(int proc, Task task, Node node)**|**ADD STUFF HERE**|