## 2. AVL Trees – Conceptual Understanding

An **AVL Tree** is a self-balancing Binary Search Tree named after its inventors, Adelson-Velsky and Landis.

It maintains the BST ordering property while keeping the height balanced after insertions and deletions.

### 2.1 Why Do We Need AVL Trees?

A normal BST can become skewed if values are inserted in sorted order. That can make search, insertion, and deletion O(n).

An AVL tree performs rotations when necessary to keep its height O(log n).

### 2.2 Balance Factor

The balance factor of a node is:

```text
Balance Factor = Height(left subtree) - Height(right subtree)
```

For an AVL tree, every node must have a balance factor of:

```text
-1, 0, or +1
```

Interpretation:

| Balance factor | Meaning |
|---:|---|
| 0 | Left and right subtree heights are equal |
| +1 | Left subtree is one level taller |
| -1 | Right subtree is one level taller |
| +2 or -2 | Node is unbalanced and needs rebalancing |

The exact height convention can vary in implementations, but the balance-factor difference must be consistent.

### 2.3 AVL Rotations

An AVL tree uses four standard rotation cases:

| Case | Imbalance pattern | Correction |
|---|---|---|
| LL | Left subtree of left child is too tall | Right rotation |
| RR | Right subtree of right child is too tall | Left rotation |
| LR | Right subtree of left child is too tall | Left rotation on child, then right rotation |
| RL | Left subtree of right child is too tall | Right rotation on child, then left rotation |

#### Case 1: LL Rotation

Insert: `30, 20, 10`

Before rebalancing:

```text
        30
       /
      20
     /
    10
```

The imbalance is left-left. Perform a right rotation at 30.

After:

```text
       20
      /  \\
     10  30
```

#### Case 2: RR Rotation

Insert: `10, 20, 30`

Before rebalancing:

```text
    10
      \\
       20
         \\
          30
```

The imbalance is right-right. Perform a left rotation at 10.

After:

```text
       20
      /  \\
     10  30
```

#### Case 3: LR Rotation

Insert: `30, 10, 20`

Before rebalancing:

```text
        30
       /
      10
        \\
         20
```

Steps:
1. Left-rotate at 10.
2. Right-rotate at 30.

After:

```text
       20
      /  \\
     10  30
```

#### Case 4: RL Rotation

Insert: `10, 30, 20`

Before rebalancing:

```text
    10
      \\
       30
      /
     20
```

Steps:
1. Right-rotate at 30.
2. Left-rotate at 10.

After:

```text
       20
      /  \\
     10  30
```

### 2.4 How AVL Insertion Works

1. Insert the new key using normal BST insertion.
2. Update the heights of nodes on the path back to the root.
3. Calculate each node's balance factor.
4. If a node becomes unbalanced, identify the LL, RR, LR, or RL case.
5. Apply the required rotation or rotations.

### 2.5 How AVL Deletion Works

1. Delete the target using normal BST deletion.
2. Update heights of ancestor nodes.
3. Recalculate balance factors.
4. Rebalance any unbalanced ancestors using rotations.

Unlike insertion, deletion can require rebalancing at multiple ancestors on the path toward the root.

### 2.6 AVL Complexity

| Operation | Time complexity |
|---|---:|
| Search | O(log n) |
| Insert | O(log n) |
| Delete | O(log n) |
| Traversal | O(n) |
| Single rotation | O(1) |

- Storage: O(n)
- Recursive call stack for operations: O(log n)

### 2.7 AVL Applications and Characteristics

AVL trees are useful when:
- Search operations are frequent.
- Predictable lookup performance is important.
- The tree needs strict height balancing.

Because AVL trees are more strictly balanced, lookups can be efficient. Insertions and deletions may require more rotations than in a less strictly balanced tree.

---