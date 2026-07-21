# Implementation of Single Source Shortest Path Algorithm (Dijkstra's Algorithm)

## Experiment No: 4

### Aim

To implement Dijkstra's Algorithm to find the shortest path from a single source vertex to all other vertices in a weighted graph.

---

## Objective

To determine the minimum distance between a source vertex and every other vertex using Dijkstra's Algorithm.

---

## Program Included

- Dijkstra.java

---

## Software Requirements

- Java JDK 21
- Visual Studio Code
- Git
- GitHub

---

## Algorithm

1. Initialize all distances as infinity.
2. Set the source vertex distance to 0.
3. Select the unvisited vertex with the minimum distance.
4. Mark it as visited.
5. Update the distances of its adjacent vertices.
6. Repeat until all vertices are visited.

---

## Time Complexity

| Algorithm | Time Complexity |
|-----------|-----------------|
| Dijkstra | O(V²) |

---

## Sample Input

Number of Vertices:

5

Adjacency Matrix:

0 10 0 30 100

10 0 50 0 0

0 50 0 20 10

30 0 20 0 60

100 0 10 60 0

Source Vertex:

0

---

## Sample Output

Vertex 0 -> Distance = 0

Vertex 1 -> Distance = 10

Vertex 2 -> Distance = 50

Vertex 3 -> Distance = 30

Vertex 4 -> Distance = 60

---

## Repository Structure

Dijkstra-Shortest-Path-DAA
│── Dijkstra.java
└── README.md

---

## Conclusion

Dijkstra's Algorithm efficiently computes the shortest path from a single source to all other vertices in a graph with non-negative edge weights. It is widely used in routing, navigation systems, and network optimization.

---

## Author

Ashin D