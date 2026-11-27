# Part III – Breadth-First Search (BFS)

## 6. What Is BFS?

Breadth-First Search is a graph traversal algorithm that explores vertices level by level.

It starts from a source vertex, visits all its immediate neighbors, then visits the neighbors of those vertices, and continues until all reachable vertices have been visited.

BFS uses a **queue (FIFO – First In, First Out)**.

### Real-world example

In a social network:

- Level 0: You.
- Level 1: Your direct connections.
- Level 2: Connections of your connections.
- Level 3: People three connections away.

This is similar to BFS.

## 7. BFS Example

Consider:

```text
        A
       / \
      B   C
     / \ / \
    D  E F  G
```

Adjacency list:

```python
graph = {
    "A": ["B", "C"],
    "B": ["A", "D", "E"],
    "C": ["A", "F", "G"],
    "D": ["B"],
    "E": ["B"],
    "F": ["C"],
    "G": ["C"]
}
```

Starting at A:

1. Visit A and enqueue it.
2. Remove A; discover B and C.
3. Remove B; discover D and E.
4. Remove C; discover F and G.
5. Process D, E, F, and G.

BFS order:

```text
A B C D E F G
```

The exact order depends on the order of neighbors in the adjacency list.

## 8. BFS Algorithm

1. Create an empty queue.
2. Create a visited set.
3. Insert the starting vertex into the queue.
4. Mark the starting vertex as visited.
5. While the queue is not empty:
   - Remove the front element.
   - Process the current vertex.
   - Visit all its unvisited neighbors.
   - Mark each neighbor as visited before adding it to the queue.
6. Stop when the queue becomes empty.

## 9. BFS Python Implementation

```python
from collections import deque

def bfs(graph, start):
    visited = set()
    queue = deque()

    visited.add(start)
    queue.append(start)

    while queue:
        node = queue.popleft()
        print(node, end=" ")

        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)


graph = {
    "A": ["B", "C"],
    "B": ["A", "D", "E"],
    "C": ["A", "F", "G"],
    "D": ["B"],
    "E": ["B"],
    "F": ["C"],
    "G": ["C"]
}

bfs(graph, "A")
```

Output:

```text
A B C D E F G
```

### Understanding the code

- `deque` provides efficient queue operations.
- `append()` inserts at the back.
- `popleft()` removes from the front.
- The visited set prevents repeated processing and infinite loops in cyclic graphs.
- Mark a neighbor visited when enqueueing it, not later, so it is not added multiple times.

## 10. BFS Complexity

For an adjacency list:

- **Time:** O(V + E)
- **Auxiliary space:** O(V)

Every vertex is visited at most once, and every adjacency-list edge is examined a constant number of times.

For an adjacency matrix, BFS takes O(V²), because scanning neighbors requires examining a full row.

## 11. BFS Applications and Problem Solving

### 11.1 Shortest path in an unweighted graph

BFS finds a path with the minimum number of edges in an unweighted graph.

Use a parent dictionary to reconstruct the path:

```python
from collections import deque

def shortest_path(graph, start, target):
    queue = deque([start])
    parent = {start: None}

    while queue:
        node = queue.popleft()

        if node == target:
            break

        for neighbor in graph[node]:
            if neighbor not in parent:
                parent[neighbor] = node
                queue.append(neighbor)

    if target not in parent:
        return None

    path = []
    current = target

    while current is not None:
        path.append(current)
        current = parent[current]

    return path[::-1]


graph = {
    "A": ["B", "C"],
    "B": ["A", "D", "E"],
    "C": ["A", "F"],
    "D": ["B"],
    "E": ["B", "F"],
    "F": ["C", "E"]
}

print(shortest_path(graph, "A", "F"))
```

Output:

```text
['A', 'C', 'F']
```

Time complexity: O(V + E).

### 11.2 Number of connected components

For an undirected graph, start a BFS from each unvisited vertex. Every new BFS discovers one connected component.

```python
from collections import deque

def count_components(graph):
    visited = set()
    count = 0

    for node in graph:
        if node not in visited:
            count += 1
            queue = deque([node])
            visited.add(node)

            while queue:
                current = queue.popleft()

                for neighbor in graph[current]:
                    if neighbor not in visited:
                        visited.add(neighbor)
                        queue.append(neighbor)

    return count


graph = {
    "A": ["B"],
    "B": ["A"],
    "C": [],
    "D": ["E", "F"],
    "E": ["D"],
    "F": ["D"]
}

print(count_components(graph))
```

Output:

```text
3
```

### 11.3 Level-order traversal

```python
from collections import deque

def bfs_levels(graph, start):
    visited = {start}
    queue = deque([start])

    while queue:
        level_size = len(queue)

        for _ in range(level_size):
            node = queue.popleft()
            print(node, end=" ")

            for neighbor in graph[node]:
                if neighbor not in visited:
                    visited.add(neighbor)
                    queue.append(neighbor)

        print()


graph = {
    "A": ["B", "C"],
    "B": ["D", "E"],
    "C": ["F", "G"],
    "D": [],
    "E": [],
    "F": [],
    "G": []
}

bfs_levels(graph, "A")
```

Output:

```text
A
B C
D E F G
```

This level-by-level pattern is also used in binary-tree level-order traversal.

---