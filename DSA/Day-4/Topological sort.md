# Part V – Topological Sorting

## 19. What Is Topological Sorting?

Topological Sorting arranges the vertices of a **Directed Acyclic Graph (DAG)** in a linear order such that every vertex appears before all the vertices it points to.

In simple terms, it determines a valid order in which tasks should be performed when some tasks depend on others.

### Real-world example: Course prerequisites

Suppose:

- Programming Fundamentals must be completed before Data Structures.
- Data Structures must be completed before Algorithms.
- Algorithms must be completed before Advanced Algorithms.
- Database Management can be completed independently.

A valid order must respect the dependencies. Database Management can appear at different positions because it has no dependency on the other courses.

## 20. Important Concepts

### Directed graph

A graph in which edges have directions.

### Directed Acyclic Graph (DAG)

A directed graph with no directed cycles. Topological sorting is possible only for a DAG.

### In-degree

The number of incoming edges to a vertex.

### Out-degree

The number of outgoing edges from a vertex.

## 21. Example

Consider the DAG with edges:

```text
5 → 2
5 → 0
4 → 0
4 → 1
2 → 3
3 → 1
```

One valid topological ordering is:

```text
5, 4, 2, 3, 1, 0
```

A DAG may have more than one valid topological ordering.

## 22. DFS-Based Topological Sort

This approach uses DFS and a stack.

### Working principle

1. Create a visited set.
2. Start DFS from an unvisited vertex.
3. Mark the current vertex as visited.
4. Recursively visit unvisited neighbors.
5. After processing all neighbors, append the current vertex to a result stack.
6. Repeat for all unvisited vertices.
7. Reverse the finishing order to obtain the topological ordering.

### Python implementation with cycle detection

Use three states:

- `0`: unvisited.
- `1`: currently being processed.
- `2`: fully processed.

If DFS reaches a vertex in state 1, a directed cycle exists.

```python
def topological_sort_dfs(graph):
    state = {node: 0 for node in graph}
    result = []

    def dfs(node):
        if state[node] == 1:
            return False

        if state[node] == 2:
            return True

        state[node] = 1

        for neighbor in graph[node]:
            if not dfs(neighbor):
                return False

        state[node] = 2
        result.append(node)
        return True

    for node in graph:
        if state[node] == 0:
            if not dfs(node):
                return None

    return result[::-1]


graph = {
    "A": ["C"],
    "B": ["C"],
    "C": ["D"],
    "D": []
}

print(topological_sort_dfs(graph))
```

Possible output:

```text
['B', 'A', 'C', 'D']
```

If a cycle exists, the implementation returns `None`.

## 23. Kahn's Algorithm (BFS Approach)

Kahn's Algorithm performs topological sorting using in-degree and a queue.

### Working principle

1. Calculate the in-degree of every vertex.
2. Add all vertices with in-degree 0 to a queue.
3. Remove a vertex from the queue and add it to the ordering.
4. Decrease the in-degree of each outgoing neighbor by one.
5. If a neighbor's in-degree becomes zero, add it to the queue.
6. Continue until the queue is empty.
7. If fewer than V vertices were processed, the graph contains a directed cycle.

### Example

For:

```text
A → C
B → C
C → D
```

Initial in-degrees:

| Vertex | In-degree |
|---|---:|
| A | 0 |
| B | 0 |
| C | 2 |
| D | 1 |

Initial queue: `[A, B]`.

- Remove A; reduce C's in-degree to 1.
- Remove B; reduce C's in-degree to 0 and enqueue C.
- Remove C; reduce D's in-degree to 0 and enqueue D.
- Remove D.

One valid result:

```text
A, B, C, D
```

### Python implementation

```python
from collections import deque

def topological_sort(graph):
    indegree = {node: 0 for node in graph}

    for node in graph:
        for neighbor in graph[node]:
            indegree[neighbor] += 1

    queue = deque(
        node for node in graph
        if indegree[node] == 0
    )

    result = []

    while queue:
        node = queue.popleft()
        result.append(node)

        for neighbor in graph[node]:
            indegree[neighbor] -= 1

            if indegree[neighbor] == 0:
                queue.append(neighbor)

    if len(result) != len(graph):
        return None

    return result


graph = {
    "A": ["C"],
    "B": ["C"],
    "C": ["D"],
    "D": []
}

print(topological_sort(graph))
```

Possible output:

```text
['A', 'B', 'C', 'D']
```

### Complexity

- Time: O(V + E).
- Auxiliary space: O(V).

### DFS vs Kahn's Algorithm

| Feature | DFS approach | Kahn's algorithm |
|---|---|---|
| Technique | DFS | BFS |
| Data structure | Stack / recursion | Queue |
| Main concept | Finishing order | In-degree |
| Cycle detection | Recursion states | Processed vertex count |
| Time | O(V + E) | O(V + E) |

### Applications

- Course prerequisite scheduling.
- Build systems and module compilation.
- Package installation order.
- Workflow scheduling.
- Dependency resolution.

---