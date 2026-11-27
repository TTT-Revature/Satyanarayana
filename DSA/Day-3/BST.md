## 8. Binary Search Trees (BST)

A **Binary Search Tree** is a binary tree that follows an ordering rule.

For a BST with unique keys:
- All values in the left subtree of a node are smaller than the node's value.
- All values in the right subtree are greater than the node's value.
- Both left and right subtrees must also be BSTs.

Example:

```text
             50
           /    \\
         30      70
        /  \\    /  \\
       20  40  60  80
```

### 8.1 Searching in a BST

Steps:
1. Start at the root.
2. If the target equals the current node, it is found.
3. If the target is smaller, move left.
4. If the target is greater, move right.
5. If the current node becomes `None`, the target is absent.

Python:

```python
def search(root, key):
    if root is None or root.value == key:
        return root

    if key < root.value:
        return search(root.left, key)

    return search(root.right, key)
```

Iterative version:

```python
def search_iterative(root, key):
    current = root

    while current is not None:
        if key == current.value:
            return current
        elif key < current.value:
            current = current.left
        else:
            current = current.right

    return None
```

### 8.2 Insertion in a BST

Insertion finds the correct empty position while preserving the BST ordering property.

Steps:
1. If the tree is empty, create a root.
2. Compare the new value with the current node.
3. Move left if smaller; move right if greater.
4. Insert when the required child position is empty.

Python:

```python
def insert(root, key):
    if root is None:
        return Node(key)

    if key < root.value:
        root.left = insert(root.left, key)
    elif key > root.value:
        root.right = insert(root.right, key)

    # This implementation ignores duplicate keys.
    return root
```

Example: Insert `65` into the example BST.

- 65 > 50, move right.
- 65 < 70, move left.
- 65 > 60, move right.
- Insert 65 as the right child of 60.

### 8.3 Deletion in a BST

Deletion has three important cases.

**Case 1: Deleting a leaf node**

A leaf has no children. Remove it directly.

Example: Delete 20.

```text
Before:                 After:

       30                    30
      /  \\                    \\
     20  40                   40
```

**Case 2: Deleting a node with one child**

Replace the node with its only child.

Example: If 30 has only a right child 40, deleting 30 makes 40 take its position.

**Case 3: Deleting a node with two children**

A common method:
1. Find the inorder successor (smallest value in the right subtree).
2. Copy its value into the node being deleted.
3. Delete the successor from its original position.

Alternatively, the inorder predecessor (largest value in the left subtree) can be used.

Python implementation using the inorder successor:

```python
def find_min(node):
    while node.left is not None:
        node = node.left
    return node


def delete(root, key):
    if root is None:
        return None

    if key < root.value:
        root.left = delete(root.left, key)

    elif key > root.value:
        root.right = delete(root.right, key)

    else:
        # Case 1 and Case 2
        if root.left is None:
            return root.right

        if root.right is None:
            return root.left

        # Case 3: two children
        successor = find_min(root.right)
        root.value = successor.value
        root.right = delete(root.right, successor.value)

    return root
```

## 9. BST Traversal and Sorted Output

Inorder traversal of a BST produces values in ascending order when keys are unique.

```python
def inorder_values(root):
    if root is None:
        return []

    return (
        inorder_values(root.left)
        + [root.value]
        + inorder_values(root.right)
    )
```

Example:

```python
root = None

for value in [50, 30, 70, 20, 40, 60, 80]:
    root = insert(root, value)

print(inorder_values(root))
```

Output:

```text
[20, 30, 40, 50, 60, 70, 80]
```

## 10. Complexity of Basic BST Operations

The time complexity of search, insertion, and deletion is O(h), where `h` is the tree height.

| Operation | Balanced BST | Worst-case skewed BST |
|---|---:|---:|
| Search | O(log n) | O(n) |
| Insert | O(log n) | O(n) |
| Delete | O(log n) | O(n) |
| Find minimum / maximum | O(log n) | O(n) |
| Traversal | O(n) | O(n) |

A normal BST does not automatically balance itself. Inserting sorted values can create a skewed tree.

## 11. Binary Tree vs Binary Search Tree

| Feature | Binary Tree | Binary Search Tree |
|---|---|---|
| Children | At most two | At most two |
| Ordering rule | No required key ordering | Left < Root < Right for unique keys |
| Searching | Generally O(n) | O(h) |
| Inorder output | No guaranteed order | Sorted order |
| Common use | Hierarchical representation | Ordered searching and updates |

## 12. Common Mistakes to Avoid

- Confusing a complete binary tree with a full or perfect binary tree.
- Forgetting that left and right child positions are different in a binary tree.
- Mixing up traversal orders.
- Assuming every binary tree is a BST.
- Assuming a normal BST always has O(log n) operations.
- Forgetting the two-child case when deleting a BST node.
- Mixing height measured in edges with height measured in nodes.
- Forgetting to handle an empty tree.

### 1.1 What is Height?

Height is the number of edges on the longest downward path from a node to a leaf. With this convention, a leaf has height 0.

For a BST with `n` nodes:
- A well-balanced BST has height approximately O(log n).
- A completely skewed BST can have height O(n).

### 1.2 Best, Average and Worst Cases

**Best case:** The target is at the root, so search takes O(1).

**Average case:** If values are inserted in an order that produces a reasonably balanced tree, operations are typically O(log n).

**Worst case:** If values are inserted in sorted order, the BST may become skewed, and operations can take O(n).

Example of a balanced-looking BST:

```text
             40
           /    \\
         20      60
        /  \\    /  \\
       10  30  50  70
```

Example of a skewed BST:

```text
       10
         \\
          20
            \\
             30
               \\
                40
```

### 1.3 Complexity Table

| Operation | Best case | Average case* | Worst case |
|---|---:|---:|---:|
| Search | O(1) | O(log n) | O(n) |
| Insert | O(1) | O(log n) | O(n) |
| Delete | O(1) | O(log n) | O(n) |
| Find minimum / maximum | O(1) | O(log n) | O(n) |
| Traversal | O(n) | O(n) | O(n) |

*Average-case O(log n) assumes a reasonably balanced shape or a suitable random insertion order; it is not guaranteed for every ordinary BST.

### 1.4 Why Does Height Matter?

Search, insertion, and deletion follow a path from the root through the tree. At each level, the algorithm moves to at most one child.

Therefore, the time is proportional to the height:

```text
O(h)
```

If the tree is balanced, `h = O(log n)`. If it is skewed, `h = O(n)`.

For example, with 1,023 nodes:
- A perfect binary tree has height 9 when height is measured in edges, so a search visits at most 10 nodes along a root-to-leaf path.
- A skewed tree can have height 1,022 and require up to 1,023 visits.

### 1.5 Example: Insertion Order Changes the Shape

Insert the following values:

```python
values = [40, 20, 60, 10, 30, 50, 70]
```

The resulting tree is balanced-looking:

```text
             40
           /    \\
         20      60
        /  \\    /  \\
       10  30  50  70
```

Now insert sorted values:

```python
values = [10, 20, 30, 40, 50]
```

The result is skewed:

```text
10
  \\
   20
     \\
      30
        \\
         40
           \\
            50
```

This motivates the use of **self-balancing binary search trees**.

### 1.6 BST Space Complexity

- Storing `n` nodes requires O(n) space.
- Recursive search, insertion, or deletion uses O(h) call-stack space.
- Iterative search uses O(1) auxiliary space.
- A recursive traversal uses O(h) stack space; in the worst case this can be O(n).

---
