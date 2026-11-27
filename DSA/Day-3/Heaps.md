# Heaps -- Min Heap, Max Heap and Operations in Python

## 1. Introduction to Heaps

A **Heap** is a specialized tree-based data structure that satisfies a
particular ordering property called the **Heap Property**. A heap is
commonly implemented using a **complete binary tree**.

Heaps are useful when we need to efficiently retrieve the smallest or
largest element from a collection.

### Applications

-   Finding the minimum or maximum element efficiently
-   Implementing priority queues
-   CPU process scheduling
-   Dijkstra's shortest path algorithm
-   Heap sort
-   Finding the Kth largest or smallest element

### Real-world example

Consider a hospital emergency department where patients are treated
according to priority. A Min Heap can efficiently maintain the patient
with the smallest priority number at the root.

------------------------------------------------------------------------

## 2. Understanding Heap Structure

### What is a Complete Binary Tree?

A binary tree is complete when:

1.  Every level is completely filled except possibly the last level.
2.  Nodes in the last level are filled from left to right.
3.  There are no gaps between nodes in the last level.

Example:

``` text
          10
        /    \\
       20     30
      /  \\   /
     40  50 60
```

This is a complete binary tree because the last level is filled from
left to right.

A heap has these properties:

-   It is always a complete binary tree.
-   Its height is O(log n).
-   The root contains the minimum or maximum element, depending on the
    heap type.
-   It does not follow the same ordering rules as a Binary Search Tree.

------------------------------------------------------------------------

## 3. Types of Heaps

There are two major types:

1.  Min Heap
2.  Max Heap

### 3.1 Min Heap

A **Min Heap** is a complete binary tree in which every parent node is
less than or equal to its children.

``` text
             10
           /    \\
         20      15
        /  \\    /  \\
       30  40  25  35
```

The heap property is:

-   10 \<= 20 and 15
-   20 \<= 30 and 40
-   15 \<= 25 and 35

The smallest element is always at the root.

``` python
heap = [10, 20, 15, 30, 40, 25, 35]
print(heap[0])  # 10
```

### 3.2 Max Heap

A **Max Heap** is a complete binary tree in which every parent node is
greater than or equal to its children.

``` text
             90
           /    \\
         70      80
        /  \\    /  \\
       40  50  60  75
```

The largest element is always at the root.

``` python
heap = [90, 70, 80, 40, 50, 60, 75]
print(heap[0])  # 90
```

### 3.3 Min Heap vs Max Heap

  -----------------------------------------------------------------------
  Feature                 Min Heap                Max Heap
  ----------------------- ----------------------- -----------------------
  Root element            Smallest                Largest

  Parent-child            Parent \<= Children     Parent \>= Children
  relationship                                    

  Priority queue use      Smallest priority first Largest priority first

  Extract operation       Extract minimum         Extract maximum
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 4. Array Representation of a Heap

Although a heap is conceptually a binary tree, it is usually implemented
using an array. Since a heap is complete, its nodes can be stored
sequentially without pointers.

Example:

``` text
             10
           /    \\
         20      15
        /  \\    /  \\
       30  40  25  35
```

Array representation:

``` python
heap = [10, 20, 15, 30, 40, 25, 35]
```

  Index      0    1    2    3    4    5    6
  ------- ---- ---- ---- ---- ---- ---- ----
  Value     10   20   15   30   40   25   35

### Index relationships

For a node at index `i` using zero-based indexing:

  Relationship        Formula
  ------------------- ----------------
  Parent index        `(i - 1) // 2`
  Left child index    `2 * i + 1`
  Right child index   `2 * i + 2`

Example: For the node at index 1 (value 20):

-   Parent index = `(1 - 1) // 2 = 0`
-   Left child index = `2 * 1 + 1 = 3`
-   Right child index = `2 * 1 + 2 = 4`

``` python
def get_parent(i):
    return (i - 1) // 2

def get_left_child(i):
    return 2 * i + 1

def get_right_child(i):
    return 2 * i + 2

heap = [10, 20, 15, 30, 40, 25, 35]

i = 1

print("Parent:", heap[get_parent(i)])
print("Left Child:", heap[get_left_child(i)])
print("Right Child:", heap[get_right_child(i)])
```

Output:

``` text
Parent: 10
Left Child: 30
Right Child: 40
```

Always check that a calculated index is within the array boundaries
before accessing it.

------------------------------------------------------------------------

## 5. Basic Heap Operations

Important heap operations include:

1.  Insertion
2.  Deletion
3.  Peek
4.  Heapify
5.  Build Heap
6.  Extract Min / Extract Max

### 5.1 Insertion in a Min Heap

Insertion adds a new element while preserving the complete binary tree
property and the Min Heap property.

The insertion process uses **Heapify Up**, also called Bubble Up or Sift
Up.

Steps:

1.  Insert the new element at the end of the array.
2.  Compare it with its parent.
3.  If the new element is smaller than its parent, swap them.
4.  Continue upward until the Min Heap property is restored.

Example: Insert 5 into:

``` text
             10
           /    \\
         20      15
        /  \\
       30  40
```

Append 5:

``` text
[10, 20, 15, 30, 40, 5]
```

Compare 5 with its parent 15 and swap. Then compare 5 with 10 and swap.

Final heap:

``` text
              5
           /    \\
         20      10
        /  \\    /
       30  40  15
```

Final array:

``` python
[5, 20, 10, 30, 40, 15]
```

Python implementation:

``` python
def insert_min_heap(heap, value):
    heap.append(value)
    i = len(heap) - 1

    while i > 0:
        parent = (i - 1) // 2

        if heap[i] < heap[parent]:
            heap[i], heap[parent] = heap[parent], heap[i]
            i = parent
        else:
            break


heap = [10, 20, 15, 30, 40]
insert_min_heap(heap, 5)
print(heap)
```

Output:

``` text
[5, 20, 10, 30, 40, 15]
```

**Time complexity: O(log n)**, because the element can move up at most
the height of the heap.

### 5.2 Insertion in a Max Heap

The process is similar, but the comparison is reversed.

Steps:

1.  Insert the element at the end.
2.  Compare it with its parent.
3.  If it is greater than its parent, swap.
4.  Continue upward until the Max Heap property is restored.

``` python
def insert_max_heap(heap, value):
    heap.append(value)
    i = len(heap) - 1

    while i > 0:
        parent = (i - 1) // 2

        if heap[i] > heap[parent]:
            heap[i], heap[parent] = heap[parent], heap[i]
            i = parent
        else:
            break


heap = [90, 70, 80, 40, 50]
insert_max_heap(heap, 100)
print(heap)
```

Output:

``` text
[100, 70, 90, 40, 50, 80]
```

**Time complexity: O(log n).**

### 5.3 Deletion in a Min Heap

Deletion usually removes the root, which is the minimum element. This is
called **Extract Min**.

The operation uses **Heapify Down**, also called Sift Down or Bubble
Down.

Steps:

1.  Save the root element.
2.  Remove the last element and move it to the root.
3.  Compare the root with its children.
4.  Swap it with the smaller child if the Min Heap property is violated.
5.  Continue downward until the property is restored.

Example: Delete 10.

Initial heap:

``` text
             10
           /    \\
         20      15
        /  \\    /  \\
       30  40  25  35
```

Move the last element (35) to the root:

``` text
             35
           /    \\
         20      15
        /  \\    /
       30  40  25
```

Swap 35 with the smaller child, 15. Then swap 35 with 25.

Final heap:

``` text
             15
           /    \\
         20      25
        /  \\    /
       30  40  35
```

Python implementation:

``` python
def heapify_down(heap, i):
    n = len(heap)

    while True:
        smallest = i
        left = 2 * i + 1
        right = 2 * i + 2

        if left < n and heap[left] < heap[smallest]:
            smallest = left

        if right < n and heap[right] < heap[smallest]:
            smallest = right

        if smallest == i:
            break

        heap[i], heap[smallest] = heap[smallest], heap[i]
        i = smallest


def extract_min(heap):
    if not heap:
        return None

    minimum = heap[0]
    last = heap.pop()

    if heap:
        heap[0] = last
        heapify_down(heap, 0)

    return minimum


heap = [10, 20, 15, 30, 40, 25, 35]
result = extract_min(heap)

print("Deleted:", result)
print("Heap:", heap)
```

Output:

``` text
Deleted: 10
Heap: [15, 20, 25, 30, 40, 35]
```

**Time complexity: O(log n).**

### 5.4 Deletion in a Max Heap

In a Max Heap, deletion usually removes the root, which is the maximum
element. This is called **Extract Max**.

The process is similar to Min Heap deletion, but the element is swapped
with the larger child.

``` python
def max_heapify_down(heap, i):
    n = len(heap)

    while True:
        largest = i
        left = 2 * i + 1
        right = 2 * i + 2

        if left < n and heap[left] > heap[largest]:
            largest = left

        if right < n and heap[right] > heap[largest]:
            largest = right

        if largest == i:
            break

        heap[i], heap[largest] = heap[largest], heap[i]
        i = largest


def extract_max(heap):
    if not heap:
        return None

    maximum = heap[0]
    last = heap.pop()

    if heap:
        heap[0] = last
        max_heapify_down(heap, 0)

    return maximum


heap = [90, 70, 80, 40, 50, 60, 75]
result = extract_max(heap)

print("Deleted:", result)
print("Heap:", heap)
```

Output:

``` text
Deleted: 90
Heap: [80, 70, 75, 40, 50, 60]
```

**Time complexity: O(log n).**

------------------------------------------------------------------------

## 6. Peek Operation

Peek returns the root element without deleting it.

-   In a Min Heap, it returns the minimum.
-   In a Max Heap, it returns the maximum.

``` python
def peek_min(heap):
    if not heap:
        return None
    return heap[0]


def peek_max(heap):
    if not heap:
        return None
    return heap[0]
```

**Time complexity: O(1).**

------------------------------------------------------------------------

## 7. Heapify Operation

Heapify restores the heap property when a node violates it.

Two common forms:

-   **Heapify Up:** Moves an element toward the root. Used after
    insertion.
-   **Heapify Down:** Moves an element toward the leaves. Used after
    root removal and during heap construction.

Example of heapify up in a Min Heap:

``` text
Before:                 After:

      10                    5
     /  \\                  / \\
    5   20                10  20
```

Example of heapify down in a Min Heap:

``` text
Before:                 After:

      40                    10
     /  \\                  / \\
    10  20                40  20
```

For larger heaps, the process continues until the correct position is
reached.

------------------------------------------------------------------------

## 8. Building a Heap

Building a heap converts an unordered array into a valid Min Heap or Max
Heap.

There are two common approaches.

### Approach 1: Repeated Insertion

Insert every array element into an initially empty heap.

Each insertion takes O(log n), so the total time is:

**O(n log n)**

### Approach 2: Bottom-Up Heap Construction

Steps:

1.  Start from the last non-leaf node.
2.  Apply Heapify Down.
3.  Move to the previous node.
4.  Continue until the root is processed.

For a zero-indexed array, the last non-leaf node is:

``` text
n // 2 - 1
```

Python implementation:

``` python
def build_min_heap(arr):
    n = len(arr)

    for i in range(n // 2 - 1, -1, -1):
        heapify_down(arr, i)

    return arr


arr = [40, 10, 30, 50, 20, 60]
print(build_min_heap(arr))
```

Output:

``` text
[10, 20, 30, 50, 40, 60]
```

**Time complexity: O(n).**

Although one heapify-down operation can take O(log n), bottom-up
construction takes O(n) overall. Most nodes are close to the leaves and
require little or no movement.

------------------------------------------------------------------------

## 9. Heap Operations -- Complexity Analysis

  Operation                        Min Heap   Max Heap
  ------------------------------ ---------- ----------
  Peek                                 O(1)       O(1)
  Insert                           O(log n)   O(log n)
  Extract root                     O(log n)   O(log n)
  Heapify Down                     O(log n)   O(log n)
  Build Heap                           O(n)       O(n)
  Search for arbitrary element         O(n)       O(n)
  Access by array index                O(1)       O(1)

### Space complexity

-   Heap storage: O(n)
-   Auxiliary space for iterative heapify: O(1)
-   Recursive heapify may use O(log n) call-stack space.

### Why is searching O(n)?

A heap only guarantees an ordering relationship between a parent and its
children. It does not guarantee that every element in the left subtree
is smaller than every element in the right subtree.

Therefore, searching for an arbitrary value may require examining all
nodes.

------------------------------------------------------------------------

## 10. Heap vs Binary Search Tree

  -----------------------------------------------------------------------
  Feature                 Heap                    Binary Search Tree
  ----------------------- ----------------------- -----------------------
  Structure               Complete binary tree    Not necessarily
                                                  complete

  Ordering                Parent-child ordering   Left subtree \< Root \<
                                                  Right subtree (for
                                                  unique keys)

  Root                    Minimum or maximum      No fixed min/max rule

  Minimum element         O(1) in Min Heap        O(h)

  Maximum element         O(1) in Max Heap        O(h)

  Search                  O(n)                    O(h)

  Insert                  O(log n)                O(h)

  Delete root/min/max     O(log n) for root       O(h), depending on
                                                  operation
  -----------------------------------------------------------------------

Here, `h` is the height of the BST. A balanced BST has O(log n) height,
while an unbalanced BST may have O(n) height.

------------------------------------------------------------------------

## 11. Python's Built-in Heap Module -- heapq

Python provides the built-in `heapq` module. By default, it implements a
**Min Heap**.

### 11.1 Creating a Min Heap

``` python
import heapq

heap = [40, 10, 30, 20, 50]
heapq.heapify(heap)

print(heap)
```

Possible output:

``` text
[10, 20, 30, 40, 50]
```

The internal array is not necessarily fully sorted. It only needs to
satisfy the heap property.

### 11.2 Inserting an Element

Use `heappush()`.

``` python
import heapq

heap = [10, 20, 30]
heapq.heappush(heap, 5)

print(heap)
```

Output:

``` text
[5, 10, 30, 20]
```

Time complexity: O(log n).

### 11.3 Removing the Minimum Element

Use `heappop()`.

``` python
import heapq

heap = [5, 10, 30, 20]
minimum = heapq.heappop(heap)

print("Removed:", minimum)
print("Heap:", heap)
```

Output:

``` text
Removed: 5
Heap: [10, 20, 30]
```

Time complexity: O(log n).

### 11.4 Accessing the Minimum Element

``` python
import heapq

heap = [10, 20, 30]
print(heap[0])
```

Output:

``` text
10
```

Time complexity: O(1).

### 11.5 Implementing a Max Heap Using heapq

A widely compatible technique is to insert negative values into `heapq`.

``` python
import heapq

heap = []

heapq.heappush(heap, -90)
heapq.heappush(heap, -70)
heapq.heappush(heap, -80)
heapq.heappush(heap, -40)

maximum = -heapq.heappop(heap)
print(maximum)
```

Output:

``` text
90
```

The smallest negative value corresponds to the largest original value.
Newer Python versions also provide max-heap operations in `heapq`; the
negative-value technique remains widely compatible.

------------------------------------------------------------------------

## 12. Practical Applications of Heaps

### 1. Hospital Emergency Management

Patients can be treated according to priority. A priority queue helps
select the next patient efficiently.

### 2. CPU Scheduling

Operating systems can use priority queues to select processes based on
scheduling priorities.

### 3. Dijkstra's Algorithm

A Min Heap helps efficiently select the vertex with the smallest
tentative distance.

### 4. Top K Problems

Heaps are useful for finding the K largest or smallest elements without
sorting the entire array.

### 5. Heap Sort

Heap Sort uses a heap to sort elements in O(n log n) time.

------------------------------------------------------------------------