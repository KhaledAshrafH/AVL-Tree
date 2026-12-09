<div align="center">

<img src="AVL-Tree-cover-rounded.png" alt="AVL Tree cover" width="100%" />

# AVL Tree

**Generic self-balancing AVL tree class template in C++: recursive insertion and deletion with LL, RR, LR and RL rotations, cached node heights, and in-order, pre-order, post-order and level-order traversals.**

<p>
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++" />
  <img src="https://img.shields.io/badge/CMake-064F8C?style=for-the-badge&logo=cmake&logoColor=white" alt="CMake" />
</p>

<a href="https://khaledashraf.vercel.app/en/projects/avl-tree"><b>Portfolio</b></a> &nbsp;•&nbsp; <a href="https://github.com/KhaledAshrafH/AVL-Tree/issues"><b>Report an Issue</b></a>

</div>

---

## 📖 About

An **AVL tree** is a binary search tree that keeps itself balanced: at every node, the heights of the left and right subtrees differ by at most one. Because of this, the height never goes above about 1.44 · log₂ *n*, so search, insertion and deletion run in **O(log *n*)** time whatever order the keys arrive in.

This project is a compact, generic `AVL<T>` class template written for the *Data Structures* course. Each node caches its height, so balance factors cost O(1), and every insertion or deletion rebalances the tree with rotations on the way back up the recursion.

## ✨ Highlights

- **`insert(value)`**: recursive BST insert, then the height and balance factor of each node on the path are updated, and a rotation is applied wherever a node is out of balance. Duplicates are ignored, so the tree behaves like a set.
- **All four imbalance cases**: LL and RR need a single rotation, LR and RL a double rotation.
- **`remove(value)`**: the three BST deletion cases (a leaf, one child, two children), with the in-order **predecessor** (the maximum of the left subtree) replacing a node that has two children. Rebalancing rotations follow on the way up.
- **Four traversals**: `inorder()`, `preOrder()`, `postOrder()` and a breadth-first `levelOrder()` that uses a `std::queue`.
- **Measured balance**: 1,000,000 sorted inserts produce a perfectly balanced tree of height 20, the minimum possible (see [Verification](#-verification)).

## 🧠 How It Works

### Rotations

After each recursive insert, the node computes `balance = height(left) − height(right)`. A value of +2 or −2 triggers one of four fixes:

| Case | Detected when | Fix | Example insert order → level order (real output) |
|---|---|---|---|
| **LL** | `balance > 1` and the key went into the left child's left subtree | `rightRotation(node)` | `30 20 10` → `20 10 30` |
| **RR** | `balance < −1` and the key went into the right child's right subtree | `leftRotation(node)` | `10 20 30` → `20 10 30` |
| **LR** | `balance > 1` and the key went into the left child's right subtree | `leftRotation(left)`, then `rightRotation(node)` | `30 10 20` → `20 10 30` |
| **RL** | `balance < −1` and the key went into the right child's left subtree | `rightRotation(right)`, then `leftRotation(node)` | `10 30 20` → `20 10 30` |

A right rotation lifts the left child and keeps the BST order (T1 < x < T2 < y < T3 < z < T4). After it, only the heights of the two moved nodes are recomputed, so a rotation is O(1):

```text
          z                                 y
         / \                              /   \
        y   T4     rightRotation(z)      x     z
       / \         ───────────────►     / \   / \
      x   T3                           T1 T2 T3 T4
     / \
    T1  T2
```

`leftRotation` is the mirror image.

### Complexity

| Operation | Time | Notes |
|---|---|---|
| `insert` | O(log *n*) | descent, then at most one single or double rotation |
| `remove` | O(log *n*) | descent, a predecessor search, then up to O(log *n*) rotations |
| Rotation | O(1) | pointer changes and two height updates |
| `inorder` / `preOrder` / `postOrder` | O(*n*) | recursive, O(log *n*) stack depth |
| `levelOrder` | O(*n*) | breadth-first with a `std::queue` |
| Height | ≤ 1.44 · log₂(*n* + 2) − 0.328 | the classic AVL bound |

## 💬 Example

`main.cpp` inserts `9 5 10 0 6 11 -1 1 2`, prints the pre-order and level-order traversals, then removes `10`. Removing `10` leaves node `9` unbalanced (left height 3, right height 1), so a right rotation makes `1` the new root:

```text
        9                                 1
       / \                              /   \
      1   10       remove(10)          0     9
     / \    \     ───────────►        /     / \
    0   5    11                     -1     5   11
   /   / \                                / \
 -1   2   6                              2   6
```

Real output (the `←` comments are added here):

```text
Traversal of the AVL tree is
9 1 0 -1 5 2 6 10 11        ← pre-order
9 1 10 0 5 11 -1 2 6        ← level-order

Traversal after deletion of 10
1 0 -1 9 5 2 6 11           ← pre-order
1 0 9 -1 5 11 2 6           ← level-order
```

Inserting `1` to `7` in ascending order triggers RR rotations and builds a perfect tree:

| Traversal | Output |
|---|---|
| `inorder()` | `1 2 3 4 5 6 7` |
| `preOrder()` | `4 2 1 3 6 5 7` |
| `postOrder()` | `1 3 2 5 7 6 4` |
| `levelOrder()` | `4 2 6 1 3 5 7` |

## 🧪 Verification

Insertion was checked with a separate test harness (not part of this repository). It reads the tree directly and checks:

- the BST order
- that every cached `height` equals the real height
- that every balance factor is in {−1, 0, +1}
- the AVL height bound
- that the in-order contents equal a `std::set` filled with the same keys

For 1,000 keys these checks run after every insert, and for larger runs every 4,999 inserts and at the end.

| Insert order | Keys in the tree | Height | Minimum possible ⌈log₂(*n* + 1)⌉ | AVL bound | Result |
|---|--:|:-:|:-:|:-:|:-:|
| 1 … 1,000,000 ascending | 1,000,000 | **20** | 20 | 28.38 | ✅ |
| 1,000,000 … 1 descending | 1,000,000 | **20** | 20 | 28.38 | ✅ |
| 1,000,000 random draws (repeats ignored) | 786,336 | **24** | 20 | 27.88 | ✅ |
| 1 … 100,000 ascending | 100,000 | 17 | 17 | 23.60 | ✅ |
| 100,000 random draws | 78,648 | 20 | 17 | 23.10 | ✅ |

Sorted input, the worst case for a plain BST (it degenerates into a linked list of height *n*), gives the minimum possible height here. Random input stays well under the AVL bound.

## 🛠️ Tech Stack

| Area | Technologies |
|---|---|
| **Language** | C++14 (class template) |
| **Build** | CMake 3.19+, g++, CLion |
| **Data structures** | AVL tree, std::queue (level-order traversal) |
| **Techniques** | Height-balanced BST, Single and double rotations (LL / RR / LR / RL), Recursive insert & delete, In-order predecessor replacement |

## 📁 Project Structure

```text
AVL-Tree
├── main.cpp          # AVL<T> class template and the demo main()
├── CMakeLists.txt    # C++14, target P2
└── LICENSE.md
```

## 🚀 Getting Started

**Prerequisites:** a C++14 compiler (tested with g++ 13.3). CMake 3.19 or newer is optional.

```bash
git clone https://github.com/KhaledAshrafH/AVL-Tree.git
cd AVL-Tree
g++ -std=c++14 -O2 main.cpp -o avl
./avl
```

With CMake:

```bash
cmake -B build
cmake --build build
./build/P2
```

## 📄 License

Distributed under the **MIT License**. See [`LICENSE.md`](LICENSE.md) for details.

---

<div align="center">
  <sub>Built by <a href="https://github.com/KhaledAshrafH">Khaled Ashraf</a> &nbsp;·&nbsp; <a href="https://khaledashraf.vercel.app/en">Portfolio</a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/5aleda4rf">LinkedIn</a></sub>
  <br />
  <sub>If you find this project useful, consider giving it a ⭐</sub>
</div>
