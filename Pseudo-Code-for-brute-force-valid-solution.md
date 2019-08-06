## Classes ##
```
public class Schedule{
    HashMap<Task, int> // int for time
}


public class Processor {
    int number;    
}

public class Task {
    int weight;
    Processor processor;
    List<Node> parentTasks;
    HashMap<Node,int> subTasks;
}
```

```
Init Tree
Init empty schedule
Set root as empty schedule

Schedule (Schedule S, List<Nodes> Reachable)
    for every reachable node n
        remove n from list
        for every processor Pi
            create a new schedule S' from S by putting n in Pi
            Update reachable with nodes reachable from n
            call schedule(schedule S', List<nodes> Reachable)
        end
    end
```