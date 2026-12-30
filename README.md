# Finding-a-Minimum-Spanning-Tree-by-Hand-with-Kruskal

## Objective
This project finds the minimum spanning tree of a weighted graph with ten points, A through J, by working the problem out by hand with Kruskal's algorithm. A minimum spanning tree connects every point using the least total edge weight without forming a loop. Networks use this idea to link sites, such as campus buildings or data centers, with the least cable or cost. Working through each edge by hand shows exactly why each edge is kept or skipped.

## Skills Learned
- Reading a weighted graph and listing every edge with its weight
- Sorting edges from lightest to heaviest before choosing any of them
- Applying Kruskal's algorithm to decide which edges to keep
- Spotting when an edge would close a loop and must be skipped
- Keeping a running tally of connected groups with a table
- Checking a result by adding the weights of the chosen edges

## Tools Used
- The exact tools were not specified. The work was done by hand with pencil and paper, and the results were photographed with a camera.

## Steps

### Part 1: Selecting the Algorithm and the Graph
The file names Kruskal's algorithm as the method used. The graph has ten points, A through J, and 21 weighted edges. The edge weights are written on the graph, and the edges are numbered in the worksheet from weight 1 to weight 21.

![Ref 1: Hand-drawn graph with points A through J and 21 edge weights, with the chosen minimum spanning tree edges drawn in darker lines.](images/ref1.png)
*Ref 1: Hand-drawn graph with points A through J and 21 edge weights, with the chosen minimum spanning tree edges drawn in darker lines.*

### Part 2: Running Kruskal's Algorithm
The worksheet lists the edges in order from weight 1 to weight 21. Each edge is marked with a check if it was kept, or an X if it was skipped. For each edge, the worksheet also records which group each point belongs to, using the table on the right.

![Ref 2: Handwritten worksheet listing edges 1 to 21 in weight order, with check marks for kept edges, X marks for skipped edges, and a table tracking connected groups.](images/ref2.png)
*Ref 2: Handwritten worksheet listing edges 1 to 21 in weight order, with check marks for kept edges, X marks for skipped edges, and a table tracking connected groups.*

Nine edges were kept: H-I (1), C-D (2), B-G (3), A-B (4), C-I (5), F-G (7), I-J (9), G-I (10), and D-E (15). Each kept edge connects two groups that were separate before it. The other twelve edges were skipped, because each would have closed a loop with edges already chosen. For example, D-I (6) was skipped because D and I were already connected through C.

### Part 3: Result
Ten points need nine edges to connect, and the worksheet has exactly nine checked edges. The total weight of the minimum spanning tree is 1 + 2 + 3 + 4 + 5 + 7 + 9 + 10 + 15, which is 56.
