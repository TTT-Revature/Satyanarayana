# Part IX – Kruskal's Minimum Spanning Tree Algorithm

## 50. What Is a Minimum Spanning Tree?

A Minimum Spanning Tree (MST) is a subset of edges in a connected, undirected, weighted graph that:

- Connects all vertices.
- Contains no cycles.
- Has the minimum possible total edge weight.

For a spanning tree with V vertices, the number of edges is exactly:

\[
V - 1
\]

## 51. Kruskal's Algorithm

Kruskal's Algorithm finds a Minimum Spanning Tree by selecting edges in ascending order of weight while avoiding cycles.

### Working principle

1. Sort all edges in ascending order of weight.
2. Select the smallest edge.
3. Check whether it creates a cycle using Union-Find.
4. If it does not create a cycle, include it in the MST.
5. Otherwise, discard it.
6. Continue until V − 1 edges are selected.

### Example

Edges:

| Edge | Weight |
|---|---:|
| A – B | 1 |
| B – C | 2 |
| A – C | 3 |
| C – D | 4 |
| B – D | 5 |
| A – D | 6 |

Selection:

1. Select A–B (1).
2. Select B–C (2).
3. Reject A–C (3), because it would create a cycle.
4. Select C–D (4).
5. Stop because four vertices are connected with three edges.

Total MST cost:

\[
1 + 2 + 4 = 7
\]

## 52. Kruskal's Algorithm – Python Implementation

```python
def kruskal(n, edges):
    parent = list(range(n))
    size = [1] * n

    def find(x):
        if parent[x] != x:
            parent[x] = find(parent[x])
        return parent[x]

    def union(x, y):
        root_x = find(x)
        root_y = find(y)

        if root_x == root_y:
            return False

        if size[root_x] < size[root_y]:
            root_x, root_y = root_y, root_x

        parent[root_y] = root_x
        size[root_x] += size[root_y]

        return True

    edges.sort(key=lambda edge: edge[2])

    mst = []
    total_cost = 0

    for u, v, weight in edges:
        if union(u, v):
            mst.append((u, v, weight))
            total_cost += weight

            if len(mst) == n - 1:
                break

    # A disconnected graph has no spanning tree
    if len(mst) != n - 1:
        return None, None

    return mst, total_cost


edges = [
    (0, 1, 1),
    (1, 2, 2),
    (0, 2, 3),
    (2, 3, 4),
    (1, 3, 5),
    (0, 3, 6)
]

mst, cost = kruskal(4, edges)

print("MST:", mst)
print("Total cost:", cost)
```

Output:

```text
MST: [(0, 1, 1), (1, 2, 2), (2, 3, 4)]
Total cost: 7
```

### Complexity

- Sorting edges: O(E log E).
- Union-Find operations: O(E α(V)) amortized.
- Overall: O(E log E).

### Applications

- Designing low-cost networks.
- Connecting cities with minimum road or cable cost.
- Network infrastructure.
- Clustering and graph optimization.

---

# Part X – Complexity and Algorithm Comparison

## 53. Comparison of the Four Main Algorithms

| Feature | Topological Sort | Dijkstra | Bellman-Ford | Union-Find |
|---|---|---|---|---|
| Purpose | Dependency ordering | Shortest path | Shortest path | Connectivity |
| Graph type | Directed DAG | Weighted, non-negative edges | Weighted, may include negative edges | Commonly undirected connectivity |
| Main technique | DFS / BFS | Greedy | Repeated relaxation | Set merging |
| Main data structure | Stack / queue | Min-heap | Edge list | Parent array |
| Cycle detection | Yes | No | Negative cycles | Undirected cycles |
| Time | O(V + E) | O((V + E) log V) | O(V × E) | O(α(V)) per operation |
| Auxiliary space | O(V) | O(V) | O(V) | O(V) |

## 54. How to Identify Which Algorithm to Use

| Problem requirement | Recommended algorithm |
|---|---|
| Task dependencies or prerequisites | Topological Sort |
| Minimum distance with non-negative edge weights | Dijkstra |
| Negative edge weights | Bellman-Ford |
| Detect a reachable negative-weight cycle | Bellman-Ford |
| Check whether two elements are connected | Union-Find |
| Merge connected groups | Union-Find |
| Detect a cycle in an undirected edge list | Union-Find |
| Minimum spanning tree | Kruskal + Union-Find |
| Shortest path in an unweighted graph | BFS |

---
