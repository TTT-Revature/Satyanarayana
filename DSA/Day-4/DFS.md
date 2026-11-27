# Part IV – Depth-First Search (DFS)

## 12. What Is DFS?

Depth-First Search is a graph traversal algorithm that explores as deeply as possible along one path before backtracking.

DFS uses either:

- Recursion, which uses the implicit call stack; or
- An explicit stack, which follows LIFO (Last In, First Out).

### Real-world example

Imagine navigating a maze:

1. Start at the entrance.
2. Choose an available path.
3. Continue moving forward.
4. If you reach a dead end, backtrack.
5. Try another path.

## 13. DFS Example

Consider:

```text
        A
       / \
      B   C
     / \ / \
    D  E F  G
```

Assuming neighbors are processed in the listed order, a DFS traversal from A is:

```text
A B D E C F G
```

DFS explores one branch before moving to another.

## 14. Recursive DFS

### Algorithm

1. Start with a source vertex.
2. Mark the vertex as visited.
3. Process the current vertex.
4. Visit each unvisited neighbor recursively.
5. Return when all neighbors have been explored.

### Python implementation

```python
def dfs_recursive(graph, node, visited):
    visited.add(node)
    print(node, end=" ")

    for neighbor in graph[node]:
        if neighbor not in visited:
            dfs_recursive(graph, neighbor, visited)


graph = {
    "A": ["B", "C"],
    "B": ["D", "E"],
    "C": ["F", "G"],
    "D": [],
    "E": [],
    "F": [],
    "G": []
}

visited = set()
dfs_recursive(graph, "A", visited)
```

Output:

```text
A B D E C F G
```

### Recursive call flow

```text
dfs(A)
  └── dfs(B)
        ├── dfs(D)
        └── dfs(E)
  └── dfs(C)
        ├── dfs(F)
        └── dfs(G)
```

The call stack remembers where to return after each branch has been explored.

### Complexity

- Time: O(V + E) using an adjacency list.
- Auxiliary space: O(V) for the visited set and recursion stack in the worst case.

Recursive DFS may hit Python's recursion-depth limit on very deep graphs.

## 15. Iterative DFS

Iterative DFS uses an explicit stack rather than recursive function calls.

### Algorithm

1. Create an empty stack.
2. Push the starting vertex.
3. While the stack is not empty:
   - Pop a vertex.
   - If it has not been visited, mark it visited.
   - Process it.
   - Push its unvisited neighbors.
4. Continue until the stack is empty.

### Python implementation

```python
def dfs_iterative(graph, start):
    visited = set()
    stack = [start]

    while stack:
        node = stack.pop()

        if node not in visited:
            visited.add(node)
            print(node, end=" ")

            # Reverse to process neighbors in listed order
            for neighbor in reversed(graph[node]):
                if neighbor not in visited:
                    stack.append(neighbor)


graph = {
    "A": ["B", "C"],
    "B": ["D", "E"],
    "C": ["F", "G"],
    "D": [],
    "E": [],
    "F": [],
    "G": []
}

dfs_iterative(graph, "A")
```

Output:

```text
A B D E C F G
```

Using `reversed()` makes the iterative traversal follow the same neighbor order as the recursive version in this example. Without reversing, the traversal can differ and still be a valid DFS.

### Complexity

- Time: O(V + E).
- Auxiliary space: O(V).

## 16. Recursive DFS vs Iterative DFS

| Feature | Recursive DFS | Iterative DFS |
|---|---|---|
| Data structure | Call stack | Explicit stack |
| Implementation | Function calls | Loop |
| Code | Usually simpler | Slightly more involved |
| Recursion-depth risk | Yes | No recursive-depth issue |
| Time | O(V + E) | O(V + E) |
| Auxiliary space | O(V) | O(V) |

## 17. BFS vs DFS

| Feature | BFS | DFS |
|---|---|---|
| Full form | Breadth-First Search | Depth-First Search |
| Exploration | Level by level | Depth by depth |
| Data structure | Queue | Stack |
| Implementation | Usually iterative | Recursive or iterative |
| Shortest path | Minimum edges in unweighted graphs | Not guaranteed |
| Cycle detection | Yes, with suitable tracking | Yes, with suitable tracking |
| Connected components | Yes | Yes |
| Time | O(V + E) | O(V + E) |
| Auxiliary space | O(V) | O(V) |

### When to use BFS

- Shortest path in an unweighted graph.
- Finding vertices at a particular distance.
- Level-by-level exploration.
- Minimum number of moves or transformations.
- Connected components.

### When to use DFS

- Exploring paths.
- Cycle detection.
- Topological sorting.
- Maze and backtracking problems.
- Connected components.
- Strongly connected component algorithms.

## 18. Common BFS/DFS Problem Patterns

| Problem | Recommended approach |
|---|---|
| Graph traversal | BFS / DFS |
| Shortest path in an unweighted graph | BFS |
| Number of islands | DFS / BFS |
| Connected components | DFS / BFS |
| Undirected cycle detection | DFS / BFS with parent tracking |
| Directed cycle detection | DFS states or Kahn's algorithm |
| Flood fill | BFS / DFS |
| Clone graph | BFS / DFS |
| Topological sorting | DFS / Kahn's algorithm |
| Non-negative weighted shortest path | Dijkstra |

### 18.1 Number of Islands

Given a 2D grid containing `1` (land) and `0` (water), count the islands. Land cells connect horizontally and vertically.

```python
def num_islands(grid):
    rows = len(grid)
    cols = len(grid[0])
    visited = set()

    def dfs(r, c):
        if (
            r < 0 or r >= rows or
            c < 0 or c >= cols or
            grid[r][c] == "0" or
            (r, c) in visited
        ):
            return

        visited.add((r, c))

        directions = [
            (1, 0), (-1, 0),
            (0, 1), (0, -1)
        ]

        for dr, dc in directions:
            dfs(r + dr, c + dc)

    count = 0

    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == "1" and (r, c) not in visited:
                count += 1
                dfs(r, c)

    return count


grid = [
    ["1", "1", "0", "0"],
    ["1", "0", "0", "1"],
    ["0", "0", "1", "1"],
    ["0", "0", "0", "0"]
]

print(num_islands(grid))
```

Output:

```text
2
```

Time: O(R × C). Space: O(R × C) in the worst case.

### 18.2 Flood Fill

Given an image represented by a 2D matrix, replace the starting pixel's color and all connected pixels of the same original color.

```python
def flood_fill(image, sr, sc, color):
    original = image[sr][sc]

    if original == color:
        return image

    rows = len(image)
    cols = len(image[0])

    def dfs(r, c):
        if (
            r < 0 or r >= rows or
            c < 0 or c >= cols or
            image[r][c] != original
        ):
            return

        image[r][c] = color

        dfs(r + 1, c)
        dfs(r - 1, c)
        dfs(r, c + 1)
        dfs(r, c - 1)

    dfs(sr, sc)
    return image
```

Time: O(R × C). Space: O(R × C) worst case due to recursion.

---