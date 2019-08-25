As decided on in the planning phase, we needed to do research on both the viable algorithms, A* and Branch-and-Bound. What we have found was that although A* can be faster if given the correct heuristics, it can be very easy for the algorithm to go off-course. Additionally, we decided that attempting to parallelise the A* algorithm would be too time consuming compared to parallelising Branch-and-Bound, which is the solution we have implemented.

The Branch-and-Bound algorithm which considers all possible solutions to an optimisation problem. This is done in a tree structure, where every node of the tree represents a partial solution to the problem i.e. a partial schedule. A partial solution node is expanded by adding one more stage,thereby creating the children of the node. There is one child for each possible choice. In our case, this means to add the next task to the current route, where every task choice is a different child node. To accelerate the search, we estimate the cost of a node. This is the finishing time of the partial schedule, plus the time taken to complete every unscheduled task. If this is larger than an already known schedule, we can stop to further expand the schedule, i.e. we bound the search. Like this we can exclude entire sub-trees from the search.

### Pruning




### Parallelisation
The parallelisation of the algorithm is done by splitting the exploration of different schedules into different threads. Each thread will take a partial schedule from a shared priority queue which sorts the schedules starting from lowest end time. If the thread decides that this partial schedule is no longer worth exploring, it will discard it and select another one from the queue.

By nature, the Branch-and-Bound algorithm is slower than A* but it guarantees an optimal scheduling. It is also much easier to parallelise compared to A*.




### Resources Used
* [[O. Sinnen ] Reducing the solution space of optimal task scheduling  ](https://researchspace.auckland.ac.nz/handle/2292/30213)
* [[O. Sinnen ] Schedule length bounds for optimal task scheduling  ](https://scheduling2014.sciencesconf.org/conference/scheduling2014/pages/OliverSinnen.pdf)
* [[M.M.#  Rahman ] Branch and Bound Algorithm for Multiprocessor Scheduling  ](https://pdfs.semanticscholar.org/1aa2/b187ee99abc19250d5dce73f390a7f65d9fe.pdf?fbclid=IwAR2C-kuNbi2AtXA_lhsHdzhaMtDefDu7T5e0nwH9ojTAS0f2YVTFcrKqp44)
* [[M.M. Rahman, M.F.I. Chowdhury] Examining Branch and Bound Strategy on Multiprocessor Task Scheduling](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.210.3983&rep=rep1&type=pdf&fbclid=IwAR1VDW3omzAIwA_KqqUOrDA2wKrskk3D4kG-CQy-jk_yPiMVEzzspERZa9s)