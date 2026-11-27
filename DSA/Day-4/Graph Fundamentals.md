# Part I – Graph Fundamentals

## 1. Introduction to Graphs

A **graph** is a non-linear data structure consisting of a collection of vertices (nodes) and edges (connections between nodes).

A graph is mathematically represented as:

\[
G = (V, E)
\]

Where:

- `G` represents the graph.
- `V` represents the set of vertices.
- `E` represents the set of edges connecting vertices.

Example:

```text
A --- B
|     |
C --- D --- E
```

Vertices:

\[
V = \{A, B, C, D, E\}
\]

Edges:

\[
E = \{(A,B),(A,C),(B,D),(C,D),(D,E)\}
\]

### Real-world applications

| Application | Graph representation |
|---|---|
| Social media | Users are vertices; relationships are edges |
| Google Maps | Locations are vertices; roads are edges |
| Computer networks | Computers are vertices; connections are edges |
| Flight booking | Airports are vertices; flights are edges |
| Web pages | Pages are vertices; hyperlinks are edges |
| Recommendation systems | Users and products are vertices; interactions are edges |

For example, in Instagram, each user can be represented as a vertex. A follow relationship is a directed edge. If User A follows User B, there is an edge from A to B.

## 2. Graph Terminology

### 2.1 Vertex (Node)

A vertex is an individual element of a graph.

```python
vertices = ["A", "B", "C", "D", "E"]
```

### 2.2 Edge

An edge is a connection between two vertices. For example, `(A, B)` represents an edge connecting A and B.

### 2.3 Adjacent Vertices

Two vertices are adjacent if an edge directly connects them.

In an undirected graph, if A is adjacent to B, B is also adjacent to A.

### 2.4 Degree of a Vertex

The degree of a vertex is the number of edges connected to it.

- Degree 0: isolated vertex.
- Degree 1: pendant vertex (often called a leaf in a tree).
- Degree 2: connected to exactly two edges.

For an undirected graph, the Handshaking Lemma states:

\[
\sum_{v \in V} degree(v) = 2E
\]

Every undirected edge contributes two to the total degree.

### 2.5 Directed Graph (Digraph)

A directed graph has edges with a specific direction.

An edge from A to B is represented as:

\[
A \rightarrow B
\]

It does not automatically mean that B can reach A directly.

Example: social-media follow relationships.

```python
graph = {
    "A": ["B"],
    "B": ["C"],
    "C": []
}
```

#### In-degree and Out-degree

- **In-degree:** number of edges entering a vertex.
- **Out-degree:** number of edges leaving a vertex.

For:

\[
A \rightarrow B,\quad C \rightarrow B,\quad B \rightarrow D
\]

Vertex B has in-degree 2 and out-degree 1.

For a directed graph:

\[
\sum InDegree(v) = E
\]

\[
\sum OutDegree(v) = E
\]

### 2.6 Undirected Graph

An undirected graph contains edges without directions. If A is connected to B, B is also connected to A.

Example:

```python
graph = {
    "A": ["B", "C"],
    "B": ["A", "D"],
    "C": ["A"],
    "D": ["B"]
}
```

Undirected edges are usually stored in both vertices' adjacency lists.

### 2.7 Weighted Graph

A weighted graph assigns a numerical value to each edge. The weight may represent distance, cost, time, latency, or fuel consumption.

```python
graph = {
    "A": [("B", 10), ("C", 15)],
    "B": [("A", 10), ("D", 20)],
    "C": [("A", 15), ("D", 5)],
    "D": [("B", 20), ("C", 5)]
}
```

Each neighbor is stored together with its edge weight.

### 2.8 Unweighted Graph

An unweighted graph has no explicit weights on its edges. Each edge is treated equally for algorithms such as BFS.

```python
graph = {
    "A": ["B", "C"],
    "B": ["A", "D"],
    "C": ["A", "D"],
    "D": ["B", "C"]
}
```

**Important:** BFS finds a path with the fewest edges in an unweighted graph. It does not necessarily find the minimum total weight in a weighted graph.

### 2.9 Other Important Terminology

| Term | Explanation |
|---|---|
| Path | Sequence of vertices connected by edges |
| Simple path | Path that does not repeat vertices |
| Cycle | Path that starts and ends at the same vertex |
| Connected graph | Every vertex is reachable from every other vertex |
| Disconnected graph | At least two vertices are not reachable from each other |
| Self-loop | Edge connecting a vertex to itself |
| Parallel edges | Multiple edges connecting the same pair of vertices |
| Isolated vertex | Vertex with degree zero |
| Connected component | Maximal connected portion of an undirected graph |
| Complete graph | Every pair of distinct vertices has an edge |
| Cyclic graph | Graph containing at least one cycle |
| Acyclic graph | Graph containing no cycles |

For a complete undirected graph with V vertices:

\[
E = \frac{V(V-1)}{2}
\]

A disconnected graph may contain several connected components, including isolated vertices.

---