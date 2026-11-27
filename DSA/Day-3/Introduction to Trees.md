## 1. Introduction to Trees

A **Tree** is a non-linear hierarchical data structure made up of nodes connected by edges. It represents relationships in which one element is the starting point and other elements branch from it.

Examples include:
- File and folder systems
- Organization charts
- HTML DOM structure
- Family trees
- Decision trees
- Database indexes

A tree with `n` nodes has exactly `n - 1` edges when it is connected and contains no cycles.

### Basic tree example

```text
             A
           /   \\
          B     C
         / \\     \\
        D   E     F
```

## 2. Tree Terminology

Consider the tree above.

| Term | Meaning | Example |
|---|---|---|
| Node | An individual element in a tree | A, B, C |
| Root | Topmost node; has no parent | A |
| Edge | Connection between two nodes | A-B |
| Parent | Immediate predecessor of a node | B is parent of D |
| Child | Immediate successor of a node | D is child of B |
| Siblings | Nodes with the same parent | B and C |
| Leaf / External node | Node with no children | D, E, F |
| Internal node | Node with at least one child | A, B, C |
| Ancestor | Any node on the path from root to a node | A and B are ancestors of E |
| Descendant | Any node below a given node | D and E are descendants of B |
| Subtree | A node and all its descendants | Subtree rooted at B |
| Degree of a node | Number of children of that node | Degree of B is 2 |
| Degree of a tree | Maximum degree among its nodes | 2 in this example |
| Path | Sequence of connected nodes | A-B-E |
| Depth | Number of edges from root to a node | Depth of E is 2 |
| Height of a node | Number of edges on the longest downward path to a leaf | Height of B is 1 |
| Height of tree | Height of its root | 2 edges in this example |
| Level | Often depth + 1 when root is level 1 | E is at level 3 |

**Height convention:** Some books count nodes instead of edges. Under the edge-count convention, a leaf has height 0 and an empty tree is often assigned height -1. Under the node-count convention, a leaf has height 1. Always state which convention is being used.

## 3. Important Properties of Trees

For a non-empty tree:
- There is exactly one root.
- Every node except the root has exactly one parent.
- There is exactly one path from the root to any node.
- A tree with `n` nodes has `n - 1` edges.
- A tree has no cycles.
- Removing any edge disconnects the tree into two components.

## 4. Types of Trees

### General Tree

A node can have any number of children.

### Binary Tree

Each node can have at most two children: a left child and a right child.

### Full / Strict Binary Tree

Every node has either zero children or exactly two children.

### Complete Binary Tree

Every level is full except possibly the last, and the last level is filled from left to right.

### Perfect Binary Tree

Every internal node has exactly two children and all leaves are at the same level.

### Balanced Binary Tree

A binary tree whose height is kept approximately logarithmic relative to the number of nodes. The exact balance condition depends on the tree type.

### Skewed Binary Tree

Every node has only one child, producing a structure similar to a linked list.

```text
Left-skewed:       Right-skewed:

      10                 10
     /                     \\
    20                      20
   /                          \\
  30                           30
```

## 5. Binary Trees

A **Binary Tree** is a tree in which each node has at most two children, conventionally named `left` and `right`.

### Python node representation

```python
class Node:
    def __init__(self, value):
        self.value = value
        self.left = None
        self.right = None


root = Node(10)
root.left = Node(20)
root.right = Node(30)
root.left.left = Node(40)
root.left.right = Node(50)
```

This creates:

```text
          10
        /    \\
       20     30
      /  \\
     40  50
```

### 5.1 Linked Representation

Each node stores:
- Data
- Reference to the left child
- Reference to the right child

This representation is flexible and commonly used for binary trees and BSTs.

### 5.2 Array Representation

A complete binary tree can be stored efficiently in an array.

For zero-based indexing, for a node at index `i`:

| Relationship | Index |
|---|---|
| Parent | `(i - 1) // 2` |
| Left child | `2 * i + 1` |
| Right child | `2 * i + 2` |

For one-based indexing:

| Relationship | Index |
|---|---|
| Parent | `i // 2` |
| Left child | `2 * i` |
| Right child | `2 * i + 1` |

Example:

```text
          10
        /    \\
       20     30
      /  \\
     40  50
```

Zero-based array:

```python
tree = [10, 20, 30, 40, 50]
```

Array representation is especially useful for complete binary trees such as heaps. For sparse trees, it can waste space because empty child positions may need placeholders.

## 6. Height and Node Counts in Binary Trees

For a binary tree with height `h`, where height is counted in edges:

- Maximum nodes at level `d` (root at level 0): `2**d`
- Maximum nodes in a tree of height `h`: `2**(h + 1) - 1`
- Minimum nodes in a tree of height `h`: `h + 1` (a skewed tree)
- Minimum possible height for `n` nodes is approximately `ceil(log2(n + 1)) - 1`.
- Maximum height for `n` nodes is `n - 1` (skewed tree).

For a perfect binary tree of height `h`:
- Total nodes: `2**(h + 1) - 1`
- Leaf nodes: `2**h`
- Internal nodes: `2**h - 1`

### Height calculation in Python

```python
def height(root):
    if root is None:
        return -1  # Height measured in edges

    left_height = height(root.left)
    right_height = height(root.right)

    return 1 + max(left_height, right_height)
```

For a single-node tree, this function returns 0.

## 7. Tree Traversals

Traversal means visiting every node in a tree in a particular order.

The four common binary-tree traversals are:
1. Inorder
2. Preorder
3. Postorder
4. Level-order

Use this tree for the examples:

```text
          A
        /   \\
       B     C
      / \\   / \\
     D   E F   G
```

### 7.1 Inorder Traversal (Left, Root, Right)

Steps:
1. Traverse the left subtree.
2. Visit the root.
3. Traverse the right subtree.

Output:

```text
D B E A F C G
```

Python:

```python
def inorder(root):
    if root is None:
        return

    inorder(root.left)
    print(root.value, end=" ")
    inorder(root.right)
```

**Use:** In a Binary Search Tree, inorder traversal visits keys in sorted order.

### 7.2 Preorder Traversal (Root, Left, Right)

Steps:
1. Visit the root.
2. Traverse the left subtree.
3. Traverse the right subtree.

Output:

```text
A B D E C F G
```

Python:

```python
def preorder(root):
    if root is None:
        return

    print(root.value, end=" ")
    preorder(root.left)
    preorder(root.right)
```

**Uses:** Copying a tree, serialization, and prefix-expression generation.

### 7.3 Postorder Traversal (Left, Right, Root)

Steps:
1. Traverse the left subtree.
2. Traverse the right subtree.
3. Visit the root.

Output:

```text
D E B F G C A
```

Python:

```python
def postorder(root):
    if root is None:
        return

    postorder(root.left)
    postorder(root.right)
    print(root.value, end=" ")
```

**Uses:** Deleting/freeing a tree and evaluating expression trees.

### 7.4 Level-order Traversal (Breadth-First Search)

Visits nodes level by level, from left to right. It uses a queue.

Output:

```text
A B C D E F G
```

Python:

```python
from collections import deque

def level_order(root):
    if root is None:
        return

    queue = deque([root])

    while queue:
        node = queue.popleft()
        print(node.value, end=" ")

        if node.left:
            queue.append(node.left)

        if node.right:
            queue.append(node.right)
```

### Traversal complexity

| Traversal | Time | Auxiliary space |
|---|---:|---:|
| Inorder | O(n) | O(h) recursive stack |
| Preorder | O(n) | O(h) recursive stack |
| Postorder | O(n) | O(h) recursive stack |
| Level-order | O(n) | O(w) queue |

Here `n` is the number of nodes, `h` is the tree height, and `w` is the maximum width. Recursive DFS can use O(n) stack space in a skewed tree.