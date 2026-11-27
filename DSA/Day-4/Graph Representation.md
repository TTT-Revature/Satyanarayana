# Part II – Graph Representation

Two common graph representations are the adjacency matrix and adjacency list.

Consider this undirected graph:

```text
A --- B
|     |
C --- D --- E
```

Edges:

```text
A - B
A - C
B - D
C - D
D - E
```

## 3. Adjacency Matrix

An adjacency matrix is a two-dimensional array used to represent connections between vertices.

If an edge exists between two vertices, the corresponding matrix position contains `1`; otherwise it contains `0`.

For the vertices A, B, C, D, E:

|   | A | B | C | D | E |
|---|---:|---:|---:|---:|---:|
| A | 0 | 1 | 1 | 0 | 0 |
| B | 1 | 0 | 0 | 1 | 0 |
| C | 1 | 0 | 0 | 1 | 0 |
| D | 0 | 1 | 1 | 0 | 1 |
| E | 0 | 0 | 0 | 1 | 0 |

### Python implementation

```python
vertices = ["A", "B", "C", "D", "E"]
n = len(vertices)

matrix = [[0] * n for _ in range(n)]

edges = [
    ("A", "B"),
    ("A", "C"),
    ("B", "D"),
    ("C", "D"),
    ("D", "E")
]

for u, v in edges:
    i = vertices.index(u)
    j = vertices.index(v)

    matrix[i][j] = 1
    matrix[j][i] = 1  # because the graph is undirected

for row in matrix:
    print(row)
```

For a directed graph, set only `matrix[i][j] = 1`, not the reverse entry.

For a weighted graph, store the weight instead of `1`. Use a consistent representation such as `None` or infinity for absent edges if zero is a valid weight.

### Adjacency matrix complexity

| Operation | Complexity |
|---|---|
| Space | O(V²) |
| Check whether an edge exists | O(1) |
| Add an edge | O(1) |
| Remove an edge | O(1) |
| Find all neighbors | O(V) |
| Remove a vertex | O(V²) in a straightforward implementation |

**Advantages**

- Easy to implement.
- Constant-time edge lookup.
- Useful for dense graphs.
- Convenient for matrix-based graph algorithms.

**Disadvantages**

- Requires O(V²) memory.
- Wastes memory for sparse graphs.
- Finding all neighbors requires scanning a row.

Use an adjacency matrix when the graph is dense, the number of vertices is relatively small, or edge-existence checks are frequent.

## 4. Adjacency List

An adjacency list stores each vertex along with a list of its neighboring vertices.

For the same graph:

```text
A -> B, C
B -> A, D
C -> A, D
D -> B, C, E
E -> D
```

### Python implementation

```python
graph = {
    "A": ["B", "C"],
    "B": ["A", "D"],
    "C": ["A", "D"],
    "D": ["B", "C", "E"],
    "E": ["D"]
}
```

### Build an adjacency list from edges

```python
vertices = ["A", "B", "C", "D", "E"]

edges = [
    ("A", "B"),
    ("A", "C"),
    ("B", "D"),
    ("C", "D"),
    ("D", "E")
]

graph = {vertex: [] for vertex in vertices}

for u, v in edges:
    graph[u].append(v)
    graph[v].append(u)

print(graph)
```

For a directed graph, add only `graph[u].append(v)`. For a weighted graph, store `(neighbor, weight)` tuples.

### Adjacency list complexity

| Operation | Complexity |
|---|---|
| Space | O(V + E) |
| Add a vertex | O(1) average with a dictionary |
| Add an edge | O(1) average |
| Check if an edge exists | O(degree of vertex) |
| Find all neighbors | O(degree of vertex) |
| Remove an edge | O(degree of vertex) |

**Advantages**

- Memory-efficient for sparse graphs.
- Easy to iterate through neighbors.
- Well suited to BFS and DFS.
- Commonly used in coding interviews.

**Disadvantages**

- Edge lookup can take O(degree of vertex).
- Slightly more involved than a matrix.

## 5. Adjacency Matrix vs Adjacency List

| Feature | Adjacency Matrix | Adjacency List |
|---|---|---|
| Representation | 2D array | Dictionary/list |
| Space | O(V²) | O(V + E) |
| Edge lookup | O(1) | O(degree) |
| Add edge | O(1) | O(1) average |
| Find neighbors | O(V) | O(degree) |
| Sparse graphs | Less efficient | More efficient |
| Dense graphs | Suitable | Suitable |

**Interview tip:** Prefer adjacency lists for most graph traversal problems unless the problem specifically requires a matrix or frequent constant-time edge lookups.

---