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

## Analysis

![Generation speed](https://iili.io/HNOqxxp.png)


_Generation speed over different size_

This graph represent the generation time of the maze in miliseconds for 3 differents maze sizes: 500x500, 1000x1000 and 1500x1500
We can observe that the generation speed differences are negligible between the different algorithms: they are all very similar even in very big maze size. We can still observe, that for the bigger sizes, that the sidewinder is slightly more efficient than the depth first search and the sidewinder is slightly more efficient than the binary tree