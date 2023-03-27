# Comparison of maze generations algorithm in Unity
## Introduction
A maze can be defined as a network of paths and hedges, designed as a puzzle through which one has to find a way. 

In more scientific terms, we can also represent it as a graph finite amount of interconnected nodes with as least one solution to link the two endpoints. _[1]_

A connection between two points is called a hallway. A node connected to only one hallway is called a dead-end.

**Evaluation proposal:** 
Evaluation of differents maze generating algorithm on Unity 2D
The mazes will be generated on Unity tilemaps for rendering. I will evaluate and compare the generation speed, as well as the complexity on differents maze generation algorithms. The test algorithms will be : 
- Sidewinder Algorithm
- Depth first search
- Binary Tree Algorithm

## Implementation and evaluation methodology
The algorithms are implemented in the Unity game engine, and the generated mazes are displayed in the game view using tilemaps. To implement the algorithms, I used a tutorial for each of them _[2],[3],[4]_ explaining how the algorithm works and how to implement it.

The evalution of the generation speed can be done very simply by adding a timer between the beginning and the end of the generation.

The evaluation of the complexity is more complex, as there is not universal indicator of a maze complexity. However, by defining maze as a graph of interconnected nodes, we can create two relevants criterias: the lenght of the solution and the number of hallways. 

The lenght of the solution is the number of nodes that the shortest path from one endpoint to another pass trough. 

The number of hallways is the number of connections between two points that exists in the maze.

The value of theses indicators is not always exactly the same at each measurements, so to have to best value as possible I decided to repeat each measurements 10 time and take the average.

The measurements are done with the following hardware:
- Intel(R) Xeon(R) CPU E5-2667 v3 @ 3.20GHz
-12 Go RAM
- QEMU QEMU HARDDISK SCSI Disk Device (ssd disk)
- NVIDIA GeForce GTX 1080





## Analysis

![Generation speed](https://iili.io/HNOE8ge.png)


_Generation speed over different size_

This graph represent the generation time of the maze in miliseconds for 3 differents maze sizes: 500x500, 1000x1000 and 1500x1500
We can observe that the generation speed differences are negligible between the different algorithms: they are all very similar even in very big maze size. We can still observe, that for the bigger sizes, that the sidewinder is slightly more efficient than the depth first search and the sidewinder is slightly more efficient than the binary tree


![Solution lenght](https://iili.io/HNOEzf1.png)

_Solution length over different size_

Let's now look at the length of the solution, one of the two criteria of complexity we measure. This graph show the length of the solution (the shortest path between the two endpoints) in number of nodes over different maze sizes. For time and performance saving, the chosen maze size are smaller than the one used for the measuring of generation speed. We can observe that the depth first search algorithm's solution is far longer than the sidewinder's and binary tree's solutions. It reach almost 5000 for a 150x150 maze, while the other two are very similar and don't go higher than a few hundreds. The solutions of the sidewinder generated algorithm seems to be slightly longer than the one of the binary tree generated algorithm, but the difference is not significant.

The measures for the binary tree algorithm also show something interesting: 
- The value for a 25x25 maze is always 48
- The value for a 50x50 maze is always 98
- The value for a 75x75 maze is always 148
- The value for a 100x100 maze is always 198
- The value for a 150x150 maze is always 298

We can suppose that the _O_ solution lenght of a binary tree generated maze is always _O(xy - 2)_ where _x_ is the maze width and _y_ is the maze height

![Number of hallways](https://i.postimg.cc/pTBWLnc5/image-2023-03-27-165800765.png)

_Number of hallways over different size_

Finally, let's look at our second criteria for complexity: the number of hallways (a hallway is a connexion between two nodes). The result are similar, but the differences are lower. The depth first search is still the most complex one, with around 1500 to 2000 hallways for a 150x150 maze. The sidewinder and binary tree are again much lower and very close to each other. 

For the number of hallways, the binary tree algorithm doesn't generate a fixed value as it does for the solution length.

## Conclusion

The sidewinder appears to be the best algorithm to generate a complex maze as it's by far the most complex one, for both solution lenght and complexity, without any significant change on the time needed for generation. However, the binary tree algorithm can also be a good choice in the context of a video game as its solution lenght will always be the same over different generations with the same size. 

To make this evaluation more complete and exhaustive, it could add others maze generation algorithms, such as Randomized Kruskal's algorithm or Randomized Prims's algorithm

**Sources**

[1] : The Complexity and Difficulty of a Maze, Michael Scott McClendon, University of Central Oklahoma

[2]: https://weblog.jamisbuck.org/2011/2/3/maze-generation-sidewinder-algorithm

[3]: https://weblog.jamisbuck.org/2011/2/1/maze-generation-binary-tree-algorithm.html

[4]: http://www.migapro.com/depth-first-search/#:~:text=Depth%2Dfirst%20search%20is%20an,can't%20go%20any%20further.