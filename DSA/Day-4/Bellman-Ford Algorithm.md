# Part VII – Shortest Path: Bellman-Ford Algorithm

## 32. What Is Bellman-Ford?

Bellman-Ford is a single-source shortest-path algorithm that supports negative edge weights and can detect reachable negative-weight cycles.

Unlike Dijkstra, it repeatedly relaxes all edges.

## 33. Negative Edge Weights

A negative edge has a weight less than zero.

Example:

```text
A → B = 5
B → C = -3
A → C = 6
```

The path A → B → C has cost:

\[
5 + (-3) = 2
\]

This is shorter than the direct path from A to C, which costs 6.

Negative weights can represent credits, discounts, gains/losses, or other mathematical costs.

## 34. Why Dijkstra Fails with Negative Edges

Consider:

```text
S → A = 2
S → B = 5
B → A = -10
```

Dijkstra may process A when its current distance is 2. But the route through B gives:

\[
5 + (-10) = -5
\]

The actual shortest distance to A is -5. Negative edges violate Dijkstra's greedy assumption.

Bellman-Ford handles this through repeated relaxation.

## 35. Negative-Weight Cycle

A negative-weight cycle is a cycle whose total edge weight is negative.

Example:

```text
A → B = 4
B → C = -6
C → A = 1
```

Total:

\[
4 + (-6) + 1 = -1
\]

By repeatedly traversing this cycle, the path cost can decrease without bound. Therefore, no finite shortest path exists for vertices reachable through the cycle.

Bellman-Ford can detect reachable negative-weight cycles.

## 36. Bellman-Ford Working Principle

The central idea is to relax every edge repeatedly, V − 1 times, where V is the number of vertices.

A shortest simple path in a graph with V vertices can contain at most V − 1 edges.

### Algorithm

1. Initialize all distances to infinity.
2. Set the source distance to 0.
3. Repeat V − 1 times:
   - Visit every edge.
   - Relax the edge if a shorter path is found.
4. Perform one additional pass over all edges.
5. If any distance can still be reduced, a reachable negative-weight cycle exists.

## 37. Bellman-Ford Example

Consider this directed weighted graph:

```text
S → A = 4
S → B = 5
A → B = -2
A → C = 6
B → C = 3
```

Find shortest distances from S.

Initial distances:

| Vertex | Distance |
|---|---:|
| S | 0 |
| A | ∞ |
| B | ∞ |
| C | ∞ |

There are 4 vertices, so:

\[
V - 1 = 3
\]

### Pass 1

Process each edge:

- S → A: `0 + 4 = 4`, so A becomes 4.
- S → B: `0 + 5 = 5`, so B becomes 5.
- A → B: `4 - 2 = 2`, so B becomes 2.
- A → C: `4 + 6 = 10`, so C becomes 10.
- B → C: `2 + 3 = 5`, so C becomes 5.

After Pass 1:

| Vertex | Distance |
|---|---:|
| S | 0 |
| A | 4 |
| B | 2 |
| C | 5 |

Passes 2 and 3 make no changes.

Final shortest distances:

| Vertex | Distance |
|---|---:|
| S | 0 |
| A | 4 |
| B | 2 |
| C | 5 |

## 38. Bellman-Ford Python Implementation

```python
def bellman_ford(vertices, edges, source):
    dist = {
        vertex: float('inf')
        for vertex in vertices
    }

    dist[source] = 0
    V = len(vertices)

    # Relax all edges V - 1 times
    for _ in range(V - 1):
        updated = False

        for u, v, weight in edges:
            if dist[u] != float('inf'):
                new_dist = dist[u] + weight

                if new_dist < dist[v]:
                    dist[v] = new_dist
                    updated = True

        # Early stopping
        if not updated:
            break

    # Detect a reachable negative-weight cycle
    for u, v, weight in edges:
        if (
            dist[u] != float('inf')
            and dist[u] + weight < dist[v]
        ):
            return None

    return dist


vertices = ["S", "A", "B", "C"]

edges = [
    ("S", "A", 4),
    ("S", "B", 5),
    ("A", "B", -2),
    ("A", "C", 6),
    ("B", "C", 3)
]

print(bellman_ford(vertices, edges, "S"))
```

Output:

```text
{'S': 0, 'A': 4, 'B': 2, 'C': 5}
```

### Understanding the code

- Initialize source distance to zero and all others to infinity.
- Relax all edges V − 1 times.
- Use an `updated` flag for early stopping if a full pass makes no changes.
- Perform one extra pass to detect a reachable negative cycle.
- Check that `dist[u]` is finite before relaxing, so an unreachable negative cycle is not reported as reachable from the source.

The implementation returns `None` if a reachable negative-weight cycle is detected.

## 39. Bellman-Ford Complexity

- Initialization: O(V).
- Relaxation: O(V × E).
- Negative-cycle detection: O(E).
- Total time: O(V × E).
- Auxiliary space: O(V).

### Advantages

- Handles negative edge weights.
- Detects reachable negative-weight cycles.
- Works with directed and undirected graphs when edges are represented appropriately.

### Disadvantages

- Often slower than Dijkstra for non-negative weighted graphs.
- Repeatedly processes all edges.

### Applications

- Financial arbitrage modeling.
- Networks with negative costs.
- Currency-exchange models.
- Negative-cycle detection.

## 40. Dijkstra vs Bellman-Ford

| Feature | Dijkstra | Bellman-Ford |
|---|---|---|
| Approach | Greedy | Repeated relaxation |
| Edge weights | Non-negative | Positive, zero, or negative |
| Negative-cycle detection | No | Yes, reachable from source |
| Common data structure | Min-heap | Edge list |
| Time | O((V + E) log V) | O(V × E) |
| Typical performance on non-negative sparse graphs | Faster | Usually slower |

### Which algorithm should you use?

- All edge weights are non-negative: use Dijkstra.
- Negative edge weights are present: use Bellman-Ford.
- Need to detect a reachable negative-weight cycle: use Bellman-Ford.

---