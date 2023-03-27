# Comparison of maze generations algorithm in Unity
## Introduction
A maze can be defined as a network of paths and hedges, designed as a puzzle through which one has to find a way. 

In more scientific terms, we can also represent it as a graph finite amount of interconnected nodes with as least one solution to link the two endpoints.  [1]. 

A connection between two points is called a hallway. A node connected to only one hallway is called a dead-end.

**Evaluation proposal:** 
Evaluation of differents maze generating algorithm on Unity 2D
The mazes will be generated on Unity tilemaps for rendering. I will evaluate and compare the generation speed, as well as the complexity on differents maze generation algorithms. The test algorithms will be : 
- Sidewinder Algorithm
- Depth first search
- Binary Tree Algorithm
