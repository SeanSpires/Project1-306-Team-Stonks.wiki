As decided on in the planning phase, we needed to do research on both the viable algorithms, A* and Branch-and-Bound. What we have found was that although A* can be faster if given the correct heuristics, it can be very easy for the algorithm to go off-course. Additionally, we decided that attempting to parallelize the A* algorithm would be too time consuming compared to parallelising Branch-and-Bound.

By nature, the Branch and bound algorithm is slower than A* but it guarantees an optimal scheduling. It is also much easier to parallelize compared to A*.








### Resources Used
* [[M M Rahman ] Branch and Bound Algorithm for Multiprocessor Scheduling  ](https://pdfs.semanticscholar.org/1aa2/b187ee99abc19250d5dce73f390a7f65d9fe.pdf?fbclid=IwAR2C-kuNbi2AtXA_lhsHdzhaMtDefDu7T5e0nwH9ojTAS0f2YVTFcrKqp44)
* [[M.M. Rahman, M.F.I. Chowdhury] Examining Branch and Bound Strategy on Multiprocessor Task Scheduling](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.210.3983&rep=rep1&type=pdf&fbclid=IwAR1VDW3omzAIwA_KqqUOrDA2wKrskk3D4kG-CQy-jk_yPiMVEzzspERZa9s)