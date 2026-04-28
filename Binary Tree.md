

## 🚀 A Complete, “Never‑Forget” Guide to Binary‑Tree Traversals in Python  

The whole trick to solving **any** binary‑tree problem is to pick the right **traversal** (order in which you visit nodes) and then **reuse** that pattern every time.  
Below you will find  

| What you get | Why it helps |
|--------------|--------------|
| **A single, parameter‑driven DFS template** that you can copy‑paste for 95 % of the problems. | No need to memorize three different recursive functions – you just change one string (`'pre'`, `'in'`, `'post'`). |
| **Iterative versions** for every order (no stack‑overflow, easy to debug). | Some interviewers want non‑recursive code, and deep trees can blow the recursion limit. |
| **Level‑order (BFS) and its variations**. | BFS is the weapon of choice for “minimum depth”, “shortest path”, “level‑by‑level aggregation”, etc. |
| **Problem‑type → traversal map**. | You’ll instantly know which traversal to start with for a new question. |
| **Mini‑recipes for the 15‑20 most common LeetCode problems** (all using the templates above). | Practice → mastery. |

---

## 1️⃣ The Node Definition (copy‑paste this everywhere)

```python
from typing import List, Optional

class TreeNode:
    def __init__(self, val: int = 0,
                 left: 'TreeNode' = None,
                 right: 'TreeNode' = None):
        self.val   = val
        self.left  = left
        self.right = right
```

---

## 2️⃣ The **One‑Template‑Fits‑All** Recursive DFS  

```python
def dfs(node: Optional[TreeNode],
        order: str = 'in',          # 'pre' | 'in' | 'post'
        process: 'callable' = None) -> None:
    """
    Generic depth‑first traversal.
    `process` is an optional callback(node) that does whatever you need
    at the moment you “visit” a node.
    """
    if node is None:
        return

    if order == 'pre':
        process(node)                 # ← before children

    dfs(node.left, order, process)   # ← recurse left

    if order == 'in':
        process(node)                 # ← between children

    dfs(node.right, order, process)  # ← recurse right

    if order == 'post':
        process(node)                 # ← after children
```

**How to use it?**

```python
# Example 1 – collect nodes in‑order
ans = []
dfs(root, 'in', lambda n: ans.append(n.val))
print(ans)   # inorder list
```

You only need **one** function – the `order` argument decides where the “process” step happens.

> **Mnemonic**: **PRE‑IN‑POST** = **V**isit **B**efore, **V**isit **B**etween, **V**isit **A**fter.  
> Think “**PRE**‑view the node, **IN**‑side left‑right, **POST**‑mortem after kids”.

---

## 3️⃣ Iterative DFS (no recursion overhead)

### 3.1 Pre‑order (stack)

```python
def preorder_iter(root: Optional[TreeNode]) -> List[int]:
    if not root: return []
    stack, out = [root], []
    while stack:
        node = stack.pop()
        out.append(node.val)          # visit
        if node.right: stack.append(node.right)   # right first → left on top
        if node.left:  stack.append(node.left)
    return out
```

### 3.2 In‑order (stack)

```python
def inorder_iter(root: Optional[TreeNode]) -> List[int]:
    stack, cur, out = [], root, []
    while cur or stack:
        while cur:                     # go all the way left
            stack.append(cur)
            cur = cur.left
        cur = stack.pop()
        out.append(cur.val)            # visit
        cur = cur.right                # go right
    return out
```

### 3.3 Post‑order (two‑stack trick) – simplest mental model

```python
def postorder_iter(root: Optional[TreeNode]) -> List[int]:
    if not root: return []
    s1, s2 = [root], []
    while s1:
        node = s1.pop()
        s2.append(node)               # reversed order
        if node.left:  s1.append(node.left)
        if node.right: s1.append(node.right)
    return [n.val for n in reversed(s2)]  # pop s2 → postorder
```

### 3.4 Why have both iterative & recursive?

| Scenario | Prefer |
|----------|--------|
| **Tree is huge (depth > 1000)** | **Iterative** – avoids recursion limit |
| **You need to keep parent pointers or simulate back‑tracking** | **Iterative** (explicit stack) |
| **Quick prototype, code readability** | **Recursive** template |
| **Interview wants “no recursion”** | Show iterative versions |

---

## 4️⃣ Level‑Order (BFS) – the “queue” traversal

```python
from collections import deque

def level_order(root: Optional[TreeNode]) -> List[List[int]]:
    if not root: return []
    q, ans = deque([root]), []
    while q:
        size = len(q)               # number of nodes on this level
        lvl = []
        for _ in range(size):
            node = q.popleft()
            lvl.append(node.val)
            if node.left:  q.append(node.left)
            if node.right: q.append(node.right)
        ans.append(lvl)            # one sub‑list per level
    return ans
```

**Variations**:

| Variation | What to change |
|-----------|----------------|
| **Zigzag** (`103. Zigzag Level Order`) | Toggle direction (`left_to_right` flag) and `append` accordingly |
| **Right‑side view** (`199. Binary Tree Right Side View`) | Keep last node of each level only |
| **Average of levels** (`637. Average of Levels`) | Accumulate sum & count per level |

All of them reuse the same `while q:` loop, just change what you do inside.

---

## 5️⃣ Advanced: **Morris Traversal** (O(1) space, no recursion/stack)

```python
def inorder_morris(root: Optional[TreeNode]) -> List[int]:
    out = []
    cur = root
    while cur:
        if not cur.left:
            out.append(cur.val)
            cur = cur.right
        else:
            # Find predecessor (rightmost node in left subtree)
            pre = cur.left
            while pre.right and pre.right != cur:
                pre = pre.right
            if not pre.right:
                pre.right = cur   # create thread
                cur = cur.left
            else:
                pre.right = None  # restore tree
                out.append(cur.val)
                cur = cur.right
    return out
```

You’ll rarely need Morris, but it shows that **any traversal can be turned into O(1) space if you’re willing to modify the tree temporarily**.

---

## 6️⃣ Problem‑Type → Traversal Map  

Use this table as a **cheat‑sheet** when you first read a LeetCode (or interview) problem.

| Problem Family | Typical Traversal(s) | Why? |
|----------------|----------------------|------|
| **Print / Collect nodes** (`94`, `144`, `145`, `102`) | Pre‑/In‑/Post‑/Level‑order | Straight‑forward “visit” |
| **Validate BST** (`98`) | **In‑order** (must be sorted) | BST inorder gives increasing sequence |
| **Kth smallest in BST** (`230`) | **In‑order** (stop after k) | Early exit saves work |
| **All root‑to‑leaf paths** (`257`) | **Pre‑order** (record path while descending) | Path info is available early |
| **Path sum (does a target exist?)** (`112`) | **Pre‑order** (back‑track) | As soon as sum matches leaf, you can return |
| **Path sum (return all paths)** (`113`) | **Pre‑order** + **backtracking** | Need full paths, use a temp list |
| **Maximum path sum** (`124`) | **Post‑order** (return max branch, keep global best) | Need info from children before deciding |
| **Diameter of tree** (`543`) | **Post‑order** (max of leftDepth+rightDepth) | Same idea as path sum |
| **Height / depth of tree** (`104`) | **Post‑order** (max(childDepth)+1) | Classic bottom‑up |
| **Balanced binary tree** (`110`) | **Post‑order** (return height, bail early) | Height computation + check |
| **Invert / Mirror tree** (`226`) | **Pre‑order** (swap children while visiting) | Swap at the node you visit |
| **Symmetric tree** (`101`) | **Pre‑order** (compare left subtree with reversed right) OR **BFS** with level check | Mirror symmetry |
| **Same tree** (`100`) | **Pre‑order** (compare values while recursing) | Simple equality check |
| **Lowest Common Ancestor** (`236`) | **Post‑order** (return node if found) | Bottom‑up merge |
| **Serialise / Deserialize** (`449`, `297`) | **Pre‑order** (+ `None` markers) OR **Level‑order** | Pre‑order recreates structure, Level‑order gives compact representation |
| **Width of binary tree** (`662`) | **Level‑order** with indices | Need to know position of each node on a level |
| **Vertical order traversal** (`987`) | **Level‑order** (col, row) + sort | BFS naturally spreads columns |
| **Average of levels** (`637`) | **Level‑order** | Accumulate per level |
| **Cousins in binary tree** (`993`) | **Level‑order** (keep parent) | Need both depth & parent info |
| **Merge two binary trees** (`617`) | **Pre‑order** (add values) | Visits both trees simultaneously |
| **Construct tree from traversals** (`105`, `106`) | **Pre‑order + In‑order** (or **Post‑order + In‑order**) | Classic divide‑and‑conquer |
| **Iterative inorder / preorder / postorder** (just implement) | **Iterative** versions above | Shows you can transform recursion to loop |

> **Key rule**:  
> * **Structural changes (swap, mirror, flatten) → Pre‑order** (you are at the node **before** recursing).  
> * **Bottom‑up calculations (max, height, diameter, path sum) → Post‑order** (children are processed **first**).  
> * **BST / monotonic property → In‑order** (visiting left → node → right yields sorted order).  
> * **Level‑wise info (depth, width, right‑side view, averages) → BFS** (queue gives you “level by level”).

---

## 7️⃣ Mini‑Recipes – 10 Classic Problems Solved With The Templates

Below each solution is **short, copy‑paste ready**, and uses only the generic `dfs` or the BFS loop you saw above.

| # | Problem (LeetCode) | Core Idea | Code snippet |
|---|--------------------|-----------|--------------|
| 1 | **94 – Inorder Traversal** | Collect nodes in‑order | `ans=[]; dfs(root,'in',lambda n: ans.append(n.val)); return ans` |
| 2 | **144 – Preorder Traversal** | Collect nodes pre‑order | `ans=[]; dfs(root,'pre',lambda n: ans.append(n.val)); return ans` |
| 3 | **145 – Postorder Traversal** | Collect nodes post‑order | `ans=[]; dfs(root,'post',lambda n: ans.append(n.val)); return ans` |
| 4 | **226 – Invert Tree** | Swap children **pre‑order** | `def inv(n): if not n: return None; n.left,n.right = n.right,n.left; inv(n.left); inv(n.right); return n` |
| 5 | **101 – Symmetric Tree** | Compare left vs reversed right **pre‑order** | `def isSym(t1,t2): if not t1 and not t2: return True; if not t1 or not t2: return False; return t1.val==t2.val and isSym(t1.left,t2.right) and isSym(t1.right,t2.left)` |
| 6 | **104 – Max Depth** | **Post‑order** → height = max(left,right)+1 | `def depth(n): if not n: return 0; l=depth(n.left); r=depth(n.right); return 1+max(l,r)` |
| 7 | **110 – Balanced Binary Tree** | **Post‑order** returning height; early abort | `def isBalanced(n): def h(x): if not x: return 0; l=h(x.left); if l==-1: return -1; r=h(x.right); if r==-1 or abs(l-r)>1: return -1; return 1+max(l,r); return h(n)!=-1` |
| 8 | **112 – Path Sum** | **Pre‑order** with running sum, prune early | `def hasSum(node,target,cur=0): if not node: return False; cur+=node.val; if not node.left and not node.right: return cur==target; return hasSum(node.left,target,cur) or hasSum(node.right,target,cur)` |
| 9 | **98 – Validate BST** | **In‑order** must be increasing → keep last seen | `def isValidBST(root): stk,last=[],-float('inf'); cur=root; while stk or cur: while cur: stk.append(cur); cur=cur.left; cur=stk.pop(); if cur.val<=last: return False; last=cur.val; cur=cur.right; return True` |
|10 | **124 – Binary Tree Maximum Path Sum** | **Post‑order** returning max branch; update global best at each node | `best=-float('inf'); def gain(n): nonlocal best; if not n: return 0; l=max(gain(n.left),0); r=max(gain(n.right),0); best=max(best,n.val+l+r); return n.val+max(l,r); gain(root); return best` |

All of them are derived directly from the **generic DFS template** or the **level‑order loop**; you never need to “re‑invent” a traversal.

---

## 8️⃣ Cheat‑Sheet (copy‑paste ready)

```python
# ---------- RECURSIVE (single template) ----------
def dfs(node, order='in', process=None):
    if not node: return
    if order == 'pre':   process(node)
    dfs(node.left, order, process)
    if order == 'in':    process(node)
    dfs(node.right, order, process)
    if order == 'post':  process(node)

# ---------- ITERATIVE ----------
def preorder_iter(root):
    stack, out = [root], []
    while stack:
        n = stack.pop()
        out.append(n.val)
        if n.right: stack.append(n.right)
        if n.left:  stack.append(n.left)
    return out

def inorder_iter(root):
    stack, cur, out = [], root, []
    while cur or stack:
        while cur:
            stack.append(cur)
            cur = cur.left
        cur = stack.pop()
        out.append(cur.val)
        cur = cur.right
    return out

def postorder_iter(root):
    s1, s2 = [root], []
    while s1:
        n = s1.pop()
        s2.append(n)
        if n.left:  s1.append(n.left)
        if n.right: s1.append(n.right)
    return [n.val for n in reversed(s2)]

# ---------- LEVEL ORDER ----------
from collections import deque
def level_order(root):
    q, ans = deque([root]), []
    while q:
        lvl = []
        for _ in range(len(q)):
            n = q.popleft()
            lvl.append(n.val)
            if n.left:  q.append(n.left)
            if n.right: q.append(n.right)
        ans.append(lvl)
    return ans
```

---

## 9️⃣ How to Remember Forever – Mental Aids

| Mnemonic | Meaning |
|----------|----------|
| **PRE‑IN‑POST** = **Visit** **Before**, **Visit** **Between**, **Visit** **After** | Just picture a node with two kids: you can act **before** you go down, **while** you are between left and right, or **after** you finish both subtrees. |
| **DFS = “Deep‑First Search”** (stack) **BFS = “Breadth‑First Search”** (queue) | Stack = depth, Queue = width. |
| **“BST → In‑order → sorted”** | In‑order of a binary **search** tree yields values in increasing order. |
| **“Bottom‑up problems → Post‑order”** | You need answers from children before you can answer the parent. |
| **“Top‑down (path, sum, depth) → Pre‑order”** | You have the parent info early and can propagate it down. |
| **“Level‑wise info (min depth, width, view) → BFS”** | A queue naturally groups nodes by distance from the root. |

Write the above three bullet points on a sticky note and place it next to your monitor; within a week you’ll recall them without even thinking.

---

## 🔟 Practice Set – Solve These & You’ll Own Every Binary‑Tree Question

| # | Problem (LeetCode) | Suggested Traversal |
|---|--------------------|--------------------|
| 1 | 94 – Binary Tree Inorder Traversal | In‑order (any version) |
| 2 | 144 – Binary Tree Preorder Traversal | Pre‑order |
| 3 | 145 – Binary Tree Postorder Traversal | Post‑order |
| 4 | 102 – Binary Tree Level Order Traversal | BFS |
| 5 | 103 – Binary Tree Zigzag Level Order Traversal | BFS with flag |
| 6 | 101 – Symmetric Tree | Pre‑order (mirror) |
| 7 | 104 – Maximum Depth of Binary Tree | Post‑order |
| 8 | 110 – Balanced Binary Tree | Post‑order (early abort) |
| 9 | 112 – Path Sum | Pre‑order (backtrack) |
|10 | 113 – Path Sum II | Pre‑order + list copy |
|11 | 124 – Binary Tree Maximum Path Sum | Post‑order (global best) |
|12 | 543 – Diameter of Binary Tree | Post‑order |
|13 | 226 – Invert Binary Tree | Pre‑order |
|14 | 617 – Merge Two Binary Trees | Pre‑order |
|15 | 236 – Lowest Common Ancestor of a Binary Tree | Post‑order |
|16 | 98 – Validate Binary Search Tree | In‑order (monotonic) |
|17 | 230 – Kth Smallest Element in a BST | In‑order (stop at k) |
|18 | 199 – Binary Tree Right Side View | BFS (keep last of each level) |
|19 | 637 – Average of Levels in Binary Tree | BFS |
|20 | 105 – Construct Binary Tree from Preorder and Inorder Traversal | Use preorder & inorder recursion (divide‑conquer) |
|21 | 106 – Construct Binary Tree from Inorder and Postorder Traversal | Use postorder & inorder recursion |
|22 | 297 – Serialize and Deserialize Binary Tree | Pre‑order (or level‑order) |
|23 | 662 – Maximum Width of Binary Tree | BFS with indices |
|24 | 987 – Vertical Order Traversal of a Binary Tree | BFS (col, row, value) |
|25 | 993 – Cousins in Binary Tree | BFS (track parent) |

**Workflow for each problem**

1. **Read** the statement.  
2. **Ask**: “Do I need **pre‑/in‑/post‑** order, or **level‑order**?” (use the cheat‑sheet).  
3. **Pick** the matching template from Section 8.  
4. **Modify** the `process` callback (or the while‑loop body) to collect/compute the required answer.  
5. **Test** on a small manual tree → print the output → verify.

When you finish a problem, **compare** your solution with the official one; you’ll see that the only difference is the “process” step.

---

## 📌 TL;DR — The Only Things You Must Memorise

| What to memorize | How to recall |
|------------------|----------------|
| **`TreeNode` definition** | One line per child. |
| **One generic `dfs` function** | `order='pre'` → before, `order='in'` → between, `order='post'` → after. |
| **Iterative pre‑/in‑/post‑order** (3 short loops) | Stack‑pop order: `pre` → visit then push children; `in` → push left, pop, visit, go right; `post` → push children into second stack. |
| **Level‑order BFS** (deque) | `while q:` → pop left → push children → size‑loop for level info. |
| **When to use which** | **Pre‑order** for top‑down, **Post‑order** for bottom‑up, **In‑order** for BST property, **BFS** for level‑wise. |

If you ever forget, **open the cheat‑sheet**, copy the template, and replace the `process` (or while‑loop body) to suit the problem. Within a few weeks the patterns will be burned into your muscle memory.

Happy coding, and may every tree question become a **walk in the park**! 🌳🚀
