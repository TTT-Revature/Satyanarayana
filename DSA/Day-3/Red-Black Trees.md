## 3. Red-Black Trees – Conceptual Overview

A **Red-Black Tree** is a self-balancing Binary Search Tree in which each node is assigned a color: red or black.

The color rules ensure that the tree's height remains O(log n), so search, insertion, and deletion have logarithmic worst-case time complexity.

### 3.1 Five Red-Black Tree Properties

1. Every node is either red or black.
2. The root is black.
3. All NIL (sentinel/leaf) nodes are black.
4. A red node cannot have a red parent or red child. In other words, no two red nodes can be adjacent on a path.
5. Every path from a node to any of its descendant NIL leaves contains the same number of black nodes. This is called the **black-height** property.

These rules preserve enough balance to guarantee logarithmic height.

### 3.2 Why Is the Height O(log n)?

The red-black properties ensure that the longest root-to-leaf path is no more than twice as long as the shortest root-to-leaf path.

Consequently, the tree cannot become a long, fully skewed chain, and its height is O(log n).

### 3.3 Rebalancing

Red-Black Trees restore their rules through:
- **Recoloring:** Changing a node from red to black or black to red.
- **Rotations:** Restructuring local parent-child relationships while preserving BST ordering.

### 3.4 Red-Black Tree Insertion – Conceptual Process

1. Insert the new key as in a normal BST.
2. Color the new node red.
3. If the parent is black, no red-red violation exists and the insertion may be complete.
4. If the parent is red, examine the uncle and apply recoloring or rotations.
5. Ensure the root is black.

Why are new nodes normally red? Inserting a red node does not immediately increase the black-node count on paths. It may create a red-red violation, which is repaired.

Typical conceptual cases:
- **Red parent and red uncle:** Recolor parent and uncle black, and grandparent red; continue checking upward.
- **Red parent and black uncle:** Use rotations and recoloring. The exact rotation depends on whether the new node and parent form a line or a triangle.

### 3.5 Red-Black Tree Deletion – Conceptual Process

1. Delete the node using BST deletion principles.
2. If a red node is removed, the black-height property is generally preserved.
3. Removing a black node can reduce the black count on paths and create a temporary imbalance.
4. Use sibling cases, recoloring, and rotations to restore the properties.
5. Ensure the root is black.

Deletion repair is more involved than insertion because removing a black node can affect black height.

### 3.6 Red-Black Tree Complexity

| Operation | Time complexity |
|---|---:|
| Search | O(log n) |
| Insert | O(log n) |
| Delete | O(log n) |
| Traversal | O(n) |
| Rotation | O(1) |

Storage is O(n).

### 3.7 Common Uses

Red-Black Trees are used in ordered-map and ordered-set implementations and other systems requiring balanced ordered data.

Examples include:
- C++ `std::map` and `std::set` implementations commonly use Red-Black Trees.
- Java `TreeMap` and `TreeSet` use Red-Black Tree-based structures.
- Red-Black Tree variants are used in some operating-system and kernel data structures.

These are implementation examples; the exact internal implementation can vary by platform or library version.

---

## 4. BST vs AVL Tree vs Red-Black Tree

| Feature | Normal BST | AVL Tree | Red-Black Tree |
|---|---|---|---|
| Self-balancing | No | Yes | Yes |
| Balancing method | None | Height and balance factor | Node colors and black-height rules |
| Balance strictness | Not guaranteed | Strict | Less strict than AVL |
| Worst-case height | O(n) | O(log n) | O(log n) |
| Search | O(h) | O(log n) | O(log n) |
| Insert | O(h) | O(log n) | O(log n) |
| Delete | O(h) | O(log n) | O(log n) |
| Rebalancing | Not automatic | Rotations | Recoloring and rotations |

### 4.1 When Should We Use Each?

**Normal BST**
- Useful for learning tree ordering and operations.
- Can be suitable when data is small or tree shape is controlled.
- Does not guarantee logarithmic performance.

**AVL Tree**
- Useful when searches are frequent.
- Maintains stricter balance.
- Can perform more rotations during updates.

**Red-Black Tree**
- Useful for ordered collections with frequent insertions and deletions.
- Provides logarithmic worst-case operations.
- Its balancing rules are less strict than AVL's.

There is no universally fastest tree for every workload. Actual performance depends on implementation, data distribution, and the mix of operations.

---

## 5. Important Concepts to Remember

### BST
- Complexity is O(h), not automatically O(log n).
- Sorted insertions can create a skewed tree.
- Inorder traversal returns sorted keys when the BST has unique keys.

### AVL
- Balance factor = height(left) - height(right).
- Allowed balance factors are -1, 0, and +1.
- LL → right rotation.
- RR → left rotation.
- LR → left rotation on left child, then right rotation.
- RL → right rotation on right child, then left rotation.

### Red-Black
- Every node is red or black.
- Root and NIL leaves are black.
- Red nodes cannot be adjacent.
- Every path from a node to descendant NIL leaves has the same black height.
- Rebalancing uses recoloring and rotations.

---

## 6. Interview Questions and Answers

### 1. Why can a BST become inefficient?

If values are inserted in sorted order, the tree can become skewed. Its height can reach O(n), making search, insertion, and deletion O(n).

### 2. What is the time complexity of BST search?

O(h), where h is the height. It is O(log n) for a balanced tree and O(n) in the worst-case skewed tree.

### 3. What is the balance factor of an AVL node?

The height of its left subtree minus the height of its right subtree.

### 4. What balance factors are allowed in an AVL tree?

-1, 0, and +1.

### 5. Which rotation fixes an LL imbalance?

A right rotation.

### 6. Which rotation fixes an RR imbalance?

A left rotation.

### 7. How is an LR imbalance corrected?

First left-rotate the left child, then right-rotate the unbalanced node.

### 8. How is an RL imbalance corrected?

First right-rotate the right child, then left-rotate the unbalanced node.

### 9. What are the five Red-Black Tree properties?

1. Each node is red or black.
2. Root is black.
3. NIL leaves are black.
4. A red node cannot have a red child.
5. All paths from a node to descendant NIL leaves have equal black height.

### 10. Why are newly inserted Red-Black Tree nodes usually red?

Adding a red node does not immediately change the black-height count. Any red-red violation can then be repaired.

### 11. What operations are O(log n) in AVL and Red-Black Trees?

Search, insertion, and deletion.

### 12. Which is more strictly balanced: AVL or Red-Black?

AVL trees maintain a stricter height-balance condition. Red-Black Trees use color and black-height rules to provide a logarithmic height bound.

---