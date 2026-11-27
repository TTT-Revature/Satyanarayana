# Part VIII – Union-Find / Disjoint Set Union (DSU)

## 41. What Is Union-Find?

Union-Find, also known as **Disjoint Set Union (DSU)**, is a data structure used to manage a collection of non-overlapping sets.

It supports two main operations:

1. **Find:** Determine which set an element belongs to.
2. **Union:** Merge two different sets into one set.

Example: Initially, six users belong to separate groups:

```text
{A} {B} {C} {D} {E} {F}
```

After connecting A with B, B with C, and D with E:

```text
{A, B, C} {D, E} {F}
```

After connecting A with D:

```text
{A, B, C, D, E} {F}
```

## 42. Why Do We Need Union-Find?

Union-Find efficiently supports:

- Checking whether two elements belong to the same connected group.
- Merging two groups.
- Counting connected components.
- Detecting cycles in undirected graphs.
- Building minimum spanning trees using Kruskal's algorithm.

Repeated graph traversals can be more expensive when many connectivity and merge operations are required.

## 43. Main Operations

### Find

Find returns the representative (root) of the set containing an element.

Example:

```text
    A
   / \
  B   C
 /
D
```

A is the root, so `find(D)` returns A.

### Union

Union combines the sets containing two elements.

Initially:

```text
{A, B}   {C, D}
```

After `union(A, C)`:

```text
{A, B, C, D}
```

The representative depends on the implementation.

## 44. How Union-Find Works Internally

Union-Find commonly uses an array called `parent`.

Initially, every element is its own parent.

```text
Elements:  0  1  2  3  4  5
Parent:    0  1  2  3  4  5
```

### Step 1: Union(0, 1)

One possible parent array:

```text
Index:   0  1  2  3  4  5
Parent:  0  0  2  3  4  5
```

### Step 2: Union(1, 2)

The root of 1 is 0; the root of 2 is 2. Merge them:

```text
Index:   0  1  2  3  4  5
Parent:  0  0  0  3  4  5
```

### Step 3: Union(3, 4)

```text
Index:   0  1  2  3  4  5
Parent:  0  0  0  3  3  5
```

### Step 4: Union(2, 4)

The roots are 0 and 3. Merge the two groups. One possible result:

```text
Index:   0  1  2  3  4  5
Parent:  0  0  0  0  3  5
```

Now `find(0) == find(4)`.

## 45. Path Compression

Path Compression optimizes Find by making visited nodes point directly to the root.

Before:

```text
A
|
B
|
C
|
D
|
E
```

Finding E's root requires traversing the chain.

After path compression, each visited node points directly to A.

### Python implementation

```python
def find(parent, x):
    if parent[x] != x:
        parent[x] = find(parent, parent[x])

    return parent[x]
```

Path compression reduces future lookup costs.

## 46. Union by Rank

Rank is an upper-bound estimate of a tree's height.

When merging two sets:

- Attach the lower-rank tree below the higher-rank tree.
- If ranks are equal, attach one root below the other and increase the new root's rank by one.

```python
def union(parent, rank, x, y):
    root_x = find(parent, x)
    root_y = find(parent, y)

    if root_x == root_y:
        return

    if rank[root_x] < rank[root_y]:
        parent[root_x] = root_y

    elif rank[root_x] > rank[root_y]:
        parent[root_y] = root_x

    else:
        parent[root_y] = root_x
        rank[root_x] += 1
```

## 47. Union by Size

Union by Size attaches the smaller set under the larger set.

Example:

```text
Set 1: {A, B, C}, size 3
Set 2: {D, E}, size 2
```

After merging, the resulting set has size 5.

### Python implementation

```python
class DisjointSet:
    def __init__(self, n):
        self.parent = list(range(n))
        self.size = [1] * n

    def find(self, x):
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])

        return self.parent[x]

    def union(self, x, y):
        root_x = self.find(x)
        root_y = self.find(y)

        if root_x == root_y:
            return False

        # Attach smaller set to larger set
        if self.size[root_x] < self.size[root_y]:
            root_x, root_y = root_y, root_x

        self.parent[root_y] = root_x
        self.size[root_x] += self.size[root_y]

        return True

    def connected(self, x, y):
        return self.find(x) == self.find(y)


dsu = DisjointSet(6)

dsu.union(0, 1)
dsu.union(1, 2)
dsu.union(3, 4)

print(dsu.connected(0, 2))  # True
print(dsu.connected(0, 4))  # False

dsu.union(2, 4)

print(dsu.connected(0, 4))  # True
```

Output:

```text
True
False
True
```

## 48. Complete Union-Find Using Rank

```python
class UnionFind:
    def __init__(self, n):
        self.parent = list(range(n))
        self.rank = [0] * n
        self.components = n

    def find(self, x):
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])

        return self.parent[x]

    def union(self, x, y):
        root_x = self.find(x)
        root_y = self.find(y)

        if root_x == root_y:
            return False

        if self.rank[root_x] < self.rank[root_y]:
            self.parent[root_x] = root_y

        elif self.rank[root_x] > self.rank[root_y]:
            self.parent[root_y] = root_x

        else:
            self.parent[root_y] = root_x
            self.rank[root_x] += 1

        self.components -= 1
        return True


uf = UnionFind(5)

uf.union(0, 1)
uf.union(1, 2)
uf.union(3, 4)

print(uf.find(0) == uf.find(2))  # True
print(uf.find(0) == uf.find(4))  # False
print(uf.components)             # 2
```

The `components` variable tracks the number of separate sets. Every successful union decreases it by one.

## 49. Union-Find Applications and Problems

### 49.1 Count Connected Components

Given n vertices and an edge list, find the number of connected components.

Example:

```text
Vertices: 0, 1, 2, 3, 4, 5

Edges:
0 - 1
1 - 2
3 - 4
```

Components:

```text
{0, 1, 2}
{3, 4}
{5}
```

Expected output: `3`.

```python
def count_components(n, edges):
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
            return

        if size[root_x] < size[root_y]:
            root_x, root_y = root_y, root_x

        parent[root_y] = root_x
        size[root_x] += size[root_y]

    for u, v in edges:
        union(u, v)

    return len({find(i) for i in range(n)})


n = 6
edges = [(0, 1), (1, 2), (3, 4)]

print(count_components(n, edges))
```

Output:

```text
3
```

### 49.2 Detect a Cycle in an Undirected Graph

For every edge:

1. Find the root of the first vertex.
2. Find the root of the second vertex.
3. If both roots are equal, adding the edge creates a cycle.
4. Otherwise, merge the sets.

```python
def has_cycle(n, edges):
    parent = list(range(n))
    rank = [0] * n

    def find(x):
        if parent[x] != x:
            parent[x] = find(parent[x])
        return parent[x]

    def union(x, y):
        root_x = find(x)
        root_y = find(y)

        if root_x == root_y:
            return False

        if rank[root_x] < rank[root_y]:
            parent[root_x] = root_y

        elif rank[root_x] > rank[root_y]:
            parent[root_y] = root_x

        else:
            parent[root_y] = root_x
            rank[root_x] += 1

        return True

    for u, v in edges:
        if not union(u, v):
            return True

    return False


edges = [
    (0, 1),
    (1, 2),
    (2, 3),
    (3, 0)
]

print(has_cycle(4, edges))
```

Output:

```text
True
```

**Important:** This method detects cycles in undirected graphs. It should not be directly applied to directed graphs.

---