# Welcome to the SE306 Project One wiki #

This wiki is to document Team Stonks (Team 16)'s implementation of the Branch and Bound algorithm to solve the multi-processing scheduling problem.

The documentation of the code as well as other documents can be accessed using the side bar of this wiki.

### The Problem

As processor technology have begun to reach physical limitations, more and more computer systems have started to utilise multiple processors (parallelisation) to increase performance.
To efficiently use more than one processor, a software program must be written correspondingly. The
program must be divided or split into multiple tasks and they must be executed by the different
processors. A crucial problem for the efficiency of executing such a parallel program is how tasks are
mapped to the available processors and in which order they are executed.

A program is described by a task graph, where the nodes of the graph represent tasks and the edges represent data transfer or dependencies between the tasks. The data transfers are directed and there must
not be any cycle, which makes the graph a directed acyclic graph. Our scheduling problem now becomes the assignment of the nodes (tasks) of the graph to a given set of p processors. We also need to define the order in which the tasks are executed on the processors. The objective is to do the mapping and ordering of the tasks in such a way that the total execution time of the program is minimised.

### The Solution
The solution we have decided to implement is the Branch-and-Bound algorithm which considers all possible solutions to an optimisation problem. This is done in a tree structure, where every node of the tree represents a partial solution to the problem i.e. a partial schedule.  A partial solution node is expanded by adding one more stage,thereby creating the children of the node. There is one child for each possible choice. In our case, this means to add the next task to the current route, where every task choice is a different child node. To accelerate the search, we estimate the cost of a node. This is the finishing time of the partial schedule, plus the time taken to complete every unscheduled task. 
If this is larger than an already known schedule, we can stop to further expand the node, i.e. we bound the search. Like this we can exclude entire sub-trees from the search.


We start at the root of the tree and go straight down to
create a complete solution. Then the algorithms backtracks, modifying
one decision and creating a new complete solution. This method uses limited memory and creates a
good valid solution quickly, but the entire tree needs to be searched before one can be certain that the
optimal solution has been found. Of course, bounding is used to safely exclude as many parts of the
search tree as possible. 
