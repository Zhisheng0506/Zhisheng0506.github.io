---
title: 二叉树-最短路径长度与LCA
date: 2026-06-17 10:00:00
tags: [算法, 二叉树, LCA, 倍增, 上机考试]
---

## 题目描述

> 题目链接：[N诺/DreamJudge 1436](https://noobdream.com/DreamJudge/Issue/page/1436/)

给定二叉树，计算任意两个结点之间的最短路径长度。

```
输入:
1           ← T 组测试
4 2         ← n=4个结点, m=2次查询
2 3         ← 节点1的孩子: 左2, 右3
-1 -1       ← 节点2的孩子: 无
4 -1        ← 节点3的孩子: 左4, 右无
-1 -1       ← 节点4的孩子: 无
2 4         ← 查询: 节点2到4
1 3         ← 查询: 节点1到3

输出:
3           ← 2→1→3→4, 长度3
1           ← 1→3, 长度1
```

<!--more-->

## 核心公式

二叉树中两个节点之间的最短路径 = 经过 LCA（最近公共祖先）的折线：

```
distance(u, v) = depth[u] + depth[v] - 2 × depth[LCA]
```

```
例:
    1 (深度0)
   / \
  2   3 (深度1)
     /
    4   (深度2)

u=2, v=4:
  depth[2]=1, depth[4]=2, LCA=1, depth[1]=0
  distance = 1 + 2 - 2×0 = 3
  路径: 2→1→3→4 ✓
```

无论哪种实现，核心都是**找 LCA**。下面给出两种方法。

---

## 方法一：路径存储法（简单直观）

### 思路

1. 只存每个节点的**父节点**
2. 从 u 和 v 各自向上走到根，存储完整路径
3. 从根开始向下比较两条路径，找到分叉点 = LCA
4. 距离 = 分叉点到 u 的距离 + 分叉点到 v 的距离

### 代码

```cpp
struct Node {
    int parent;                 // 只存父节点
    Node() : parent(-1) {}
} tree[MAXN];

// 建树
for (int i = 1; i <= n; i++) {
    int l, r;
    scanf("%d %d", &l, &r);
    if (l != -1) tree[l].parent = i;
    if (r != -1) tree[r].parent = i;
}
```

建树只记录 `parent`，不需要 `left`/`right`/`depth`。给孩子赋父节点。

### 收集路径

```cpp
vector<int> pathU, pathV;

int cur = u;
while (cur != -1) {
    pathU.push_back(cur);
    cur = tree[cur].parent;
}
// pathU = [u, parent(u), ..., root]
//         从下往上排列
```

### 找 LCA 和距离

```cpp
// 从根开始（数组末尾），向下找第一个不同的节点
int i = pathU.size() - 1;  // 指向根
int j = pathV.size() - 1;  // 指向根

while (i >= 0 && j >= 0 && pathU[i] == pathV[j]) {
    i--;
    j--;
}
// 退出时 pathU[i+1] == pathV[j+1] == LCA
// i 和 j 分别是 LCA 之后 u 侧和 v 侧还要走的步数

int distance = (i + 1) + (j + 1);
```

### 图解

```
树:
    1
   / \
  2   3
     / \
    4   5

u=4, v=5:
  pathU = [4, 3, 1]
  pathV = [5, 3, 1]

从末尾(根)比较: 1==1 ✓ → i=1, j=1
                3==3 ✓ → i=0, j=0
                4≠5 ✗ → 停止

LCA = pathU[1] = 3
u到LCA: i+1 = 1步 (4→3)
v到LCA: j+1 = 1步 (5→3)
distance = 1+1 = 2 ✓
```

### 复杂度

- 每次查询 O(depth) = O(n)，最坏退化成链表 O(n)
- n ≤ 10000, m 不大时够用
- 优点：代码简单，不容易出错

---

## 方法二：倍增 LCA（经典高效）

### 倍增数组

`up[u][k]` = 节点 u 向上跳 $2^k$ 步后到达的节点。

```
up[u][0] = parent(u)
up[u][1] = parent(parent(u))    向上跳 2^1 = 2 步
up[u][2] = grandparent(...)      向上跳 2^2 = 4 步
...
up[u][k] = up[ up[u][k-1] ][k-1]   ← 跳 2^k = 2^(k-1) + 2^(k-1)
```

### 预处理

```cpp
const int LOG = 20;
int up[MAXN][LOG];

void buildUp(int n) {
    queue<int> q; q.push(1);
    up[1][0] = -1;

    while (!q.empty()) {
        int u = q.front(); q.pop();

        // 计算 up[u][1..LOG-1]
        for (int k = 1; k < LOG; k++) {
            if (up[u][k-1] != -1)
                up[u][k] = up[ up[u][k-1] ][k-1];
            else
                up[u][k] = -1;
        }

        if (tree[u].left != -1) {
            up[tree[u].left][0] = u;
            q.push(tree[u].left);
        }
        if (tree[u].right != -1) {
            up[tree[u].right][0] = u;
            q.push(tree[u].right);
        }
    }
}
```

### 查找 LCA

```cpp
int findLCA(int u, int v) {
    // 1. 让 u 更深
    if (tree[u].depth < tree[v].depth) swap(u, v);

    // 2. 把 u 提到和 v 同一深度
    int diff = tree[u].depth - tree[v].depth;
    for (int k = 0; k < LOG; k++) {
        if (diff & (1 << k)) {       // diff 的二进制第 k 位是 1
            u = up[u][k];            // u 向上跳 2^k 步
        }
    }

    if (u == v) return u;

    // 3. 一起向上跳（从大步到小步）
    for (int k = LOG - 1; k >= 0; k--) {
        if (up[u][k] != up[v][k]) {  // 不同才跳，保证不跳过 LCA
            u = up[u][k];
            v = up[v][k];
        }
    }

    return up[u][0];  // LCA = u 的父节点
}
```

### 距离计算

```cpp
int lca = findLCA(u, v);
int distance = tree[u].depth + tree[v].depth - 2 * tree[lca].depth;
```

### 深度差提升的原理

```
diff = 5 (二进制 0101):
  k=0: 5 & (1<<0) = 5 & 1 = 1 → u = up[u][0]  跳 1 步
  k=1: 5 & (1<<1) = 5 & 2 = 0 → 跳过
  k=2: 5 & (1<<2) = 5 & 4 = 1 → u = up[u][2]  跳 4 步
  总共跳了 1+4=5 步 ✓
```

把任意深度差拆成二进制，每次跳 $2^k$ 步。

---

## 两种方法对比

| | 路径存储法 | 倍增 LCA |
|------|------|------|
| 存储 | 只存 parent | up[][LOG] + depth |
| 预处理 | O(n) 建树 | O(n log n) 建 up 表 |
| 单次查询 | O(depth)，最坏 O(n) | O(log n) |
| 代码量 | ~30 行 | ~80 行 |
| 适用 | n 较小，查询少 | n 大，查询多 |
| 关键 | 路径收集 + 从根比较 | 二进制拆分深度差 |

方法一足够应对 n ≤ 10000 的机试题；方法二是更通用的 LCA 模板，未来学到树上倍增时也用得上。

---

## ⚠️ 关键坑点

### 1. 距离公式记牢

```cpp
distance = depth[u] + depth[v] - 2 × depth[lca];
```

笔算验证：叶子到叶子经过根。

### 2. 路径存储法中路径的方向

```
pathU = [u, ..., root]  ← 从 u 往根走
                        ← 数组从下往上存（0 是 u，末尾是根）
比较时从后往前（从根开始）：
```

### 3. 倍增法中 `up[1][0] = -1`

根向上跳 1 步 = -1（不存在）。循环跳到 -1 别越界。

### 4. 深度差用二进制分解

```cpp
for (int k = 0; k < LOG; k++) {
    if (diff & (1 << k)) u = up[u][k];
}
```

不是 `(diff >> k) & 1`，`diff & (1 << k)` 效果一样。

---

## 完整代码模板（方法一）

```cpp
#include <bits/stdc++.h>
using namespace std;

const int MAXN = 10005;
struct Node { int parent; Node() : parent(-1) {} } tree[MAXN];

int main() {
    int T; scanf("%d", &T);
    while (T--) {
        int n, m; scanf("%d %d", &n, &m);
        for (int i = 1; i <= n; i++) tree[i].parent = -1;
        for (int i = 1; i <= n; i++) {
            int l, r; scanf("%d %d", &l, &r);
            if (l != -1) tree[l].parent = i;
            if (r != -1) tree[r].parent = i;
        }
        while (m--) {
            int u, v; scanf("%d %d", &u, &v);
            vector<int> pu, pv;
            int cur = u;
            while (cur != -1) { pu.push_back(cur); cur = tree[cur].parent; }
            cur = v;
            while (cur != -1) { pv.push_back(cur); cur = tree[cur].parent; }
            int i = pu.size() - 1, j = pv.size() - 1;
            while (i >= 0 && j >= 0 && pu[i] == pv[j]) { i--; j--; }
            printf("%d\n", (i + 1) + (j + 1));
        }
    }
}
```

---

## 总结

| 要点 | 说明 |
|------|------|
| 路径公式 | `depth[u] + depth[v] - 2×depth[LCA]` |
| 方法一 | 存父节点 → 收集路径 → 从根比较 → 找 LCA |
| 方法二 | 倍增 up 表 → 深度对齐 → 一起跳 → 找 LCA |
| 距离 | 分叉点到 u 的步数 + 分叉点到 v 的步数 |
| 复杂度 | 方法一 O(n) 查询，方法二 O(log n) 查询 |
