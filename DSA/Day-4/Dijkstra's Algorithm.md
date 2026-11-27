# Part VI – Shortest Path: Dijkstra's Algorithm

## 24. What Is a Shortest Path?

A shortest path is the path between two vertices that has the minimum total cost or distance.

In a weighted graph, the total path cost is the sum of the weights of its edges.

Example:

| Route | Total distance |
|---|---:|
| Route 1 | 570 km |
| Route 2 | 560 km |
| Route 3 | 620 km |

The shortest route is Route 2.

## 25. What Is Dijkstra's Algorithm?

Dijkstra's Algorithm is a greedy graph algorithm used to find the shortest distance from a single source vertex to all other vertices in a weighted graph with **non-negative edge weights**.

It repeatedly selects the unprocessed vertex with the smallest known distance and relaxes its outgoing edges.

**Important:** Dijkstra's algorithm does not work correctly with negative edge weights.

## 26. Dijkstra Example

Consider this undirected weighted graph:

```text
A --4-- B
|       |
2       1
|       |
C --3-- D
 \      /
  7    5
   \  /
    E
```

Edges:

| Edge | Weight |
|---|---:|
| A – B | 4 |
| A – C | 2 |
| B – D | 1 |
| C – D | 3 |
| C – E | 7 |
| D – E | 5 |

Find shortest distances from A.

### Initial distances

| Vertex | Distance |
|---|---:|
| A | 0 |
| B | ∞ |
| C | ∞ |
| D | ∞ |
| E | ∞ |

### Step 1: Process A

- B: 0 + 4 = 4.
- C: 0 + 2 = 2.

Distances: A=0, B=4, C=2, D=∞, E=∞.

### Step 2: Process C

C has the smallest unprocessed distance, 2.

- D: 2 + 3 = 5.
- E: 2 + 7 = 9.
- A is not improved.

Distances: A=0, B=4, C=2, D=5, E=9.

### Step 3: Process B

B has distance 4.

- D through B would be 4 + 1 = 5.
- D already has distance 5, so no improvement.

### Step 4: Process D

D has distance 5.

- E through D would be 5 + 5 = 10.
- Existing E distance is 9, so no improvement.

### Step 5: Process E

No shorter distances are found.

Final distances:

| Destination | Shortest distance from A |
|---|---:|
| A | 0 |
| B | 4 |
| C | 2 |
| D | 5 |
| E | 9 |

## 27. Edge Relaxation

Relaxation checks whether a newly discovered path provides a shorter distance to a vertex.

Suppose:

- Current distance to B = 10.
- Distance to A = 3.
- Edge A → B has weight 4.

New distance:

\[
3 + 4 = 7
\]

Since 7 is less than 10:

\[
dist[B] = 7
\]

Python:

```python
if dist[node] + weight < dist[neighbor]:
    dist[neighbor] = dist[node] + weight
```

Relaxation is fundamental to Dijkstra and Bellman-Ford.

## 28. Dijkstra's Algorithm – Working Principle

1. Initialize the source distance as 0.
2. Initialize all other distances as infinity.
3. Insert the source into a min-priority queue.
4. Extract the vertex with the smallest distance.
5. Examine its neighbors.
6. Relax edges when a shorter distance is found.
7. Insert updated distances into the priority queue.
8. Repeat until the queue is empty.

Python's `heapq` module implements a min-heap.

## 29. Dijkstra Python Implementation

```python
import heapq

def dijkstra(graph, start):
    dist = {node: float('inf') for node in graph}
    dist[start] = 0

    # Heap entries: (distance, vertex)
    pq = [(0, start)]

    while pq:
        current_dist, node = heapq.heappop(pq)

        # Ignore outdated heap entries
        if current_dist > dist[node]:
            continue

        for neighbor, weight in graph[node]:
            new_dist = current_dist + weight

            if new_dist < dist[neighbor]:
                dist[neighbor] = new_dist
                heapq.heappush(pq, (new_dist, neighbor))

    return dist


graph = {
    "A": [("B", 4), ("C", 2)],
    "B": [("A", 4), ("D", 1)],
    "C": [("A", 2), ("D", 3), ("E", 7)],
    "D": [("B", 1), ("C", 3), ("E", 5)],
    "E": [("C", 7), ("D", 5)]
}

print(dijkstra(graph, "A"))
```

Output:

```text
{'A': 0, 'B': 4, 'C': 2, 'D': 5, 'E': 9}
```

### Important code sections

- `dist` stores the best known distance to each vertex.
- `pq` stores `(distance, vertex)` pairs.
- `heapq.heappop()` extracts the smallest distance.
- The outdated-entry check skips stale heap entries.
- Relaxation updates distances and inserts improved candidates.

## 30. Reconstructing the Actual Shortest Path

Maintain a `parent` dictionary recording the predecessor of each vertex.

```python
import heapq

def dijkstra_path(graph, start, target):
    dist = {node: float('inf') for node in graph}
    parent = {node: None for node in graph}

    dist[start] = 0
    pq = [(0, start)]

    while pq:
        current_dist, node = heapq.heappop(pq)

        if current_dist > dist[node]:
            continue

        if node == target:
            break

        for neighbor, weight in graph[node]:
            new_dist = current_dist + weight

            if new_dist < dist[neighbor]:
                dist[neighbor] = new_dist
                parent[neighbor] = node
                heapq.heappush(pq, (new_dist, neighbor))

    if dist[target] == float('inf'):
        return None

    path = []
    current = target

    while current is not None:
        path.append(current)
        current = parent[current]

    return path[::-1], dist[target]
```

For the example graph, the shortest path from A to E is `A -> C -> E`, with distance 9.

## 31. Dijkstra Complexity

For an adjacency list with a binary heap:

- Time: O((V + E) log V), commonly quoted.
- Auxiliary space: O(V) for distances, heap, and parent information, excluding the graph.

### Advantages

- Efficient for non-negative weighted graphs.
- Finds shortest distances from one source.
- Can reconstruct shortest paths.
- Useful in navigation and network routing.

### Disadvantages

- Does not work correctly with negative edge weights.
- Requires a priority queue for efficient implementation.

### Applications

- Navigation and maps.
- Network routing.
- Delivery route optimization.
- Game pathfinding.
- Transportation systems.

---
