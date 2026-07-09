---
title: 高山流水-双向DFS反向搜索
date: 2026-06-19 10:00:00
tags: [算法, 图论, DFS, 上机考试]
---

## 题目描述

> 题目链接：[卡码网 103. 高山流水](https://kamacoder.com/problempage.php?pid=1103)

N×M 矩阵，每个格子有一个高度。水从高处向低处或等高处流动。**第一组边界** = 左边界 + 上边界，**第二组边界** = 右边界 + 下边界。找出所有能同时流到两组边界的格子。

```
输入:
5 5
1 3 1 2 4
1 2 1 3 2
2 4 7 2 1
4 5 6 1 1
1 4 1 2 1

输出: (0-index)
0 4
1 3
1 4
2 2
3 0
3 1
4 0
4 1
```

<!--more-->

## 暴力做法（超时）

对每个格子做一次 DFS，看能否同时到达两组边界：

```cpp
for (int i = 1; i <= n; i++) {
    for (int j = 1; j <= m; j++) {
        if (canReachBoth(i, j)) {   // 每个格子独立 DFS
            cout << i-1 << " " << j-1 << endl;
        }
    }
}
```

每个格子一次 DFS 复杂度 O(nm)，总共 O((nm)²)。n,m 达到 100 时直接超时。

---

## 正确做法：从边界反向 DFS

### 核心思想转换

正向思路：从每个格子出发，看水能不能流到边界。

**反向思路**：从边界出发，"水逆流而上"——从低处往高处走，看能到达哪些格子。这样只需从边界启动 DFS，每个格子最多被访问两次。

```
正向: 水从高→低，每个格子都要试一次
反向: 水从低→高，只从边界出发，DFS 沿途标记
```

### 判断条件反转

```
正向: grid[xx][yy] <= grid[x][y]  水往低处流
反向: grid[xx][yy] >= grid[x][y]  逆流而上，往高处走
```

> **这是本题最重要的细节**：反向搜索时，不等号方向要反过来。

### 两次 DFS

```cpp
vector<vector<bool>> st1(n + 1, vector<bool>(m + 1, false));  // 能到第一组边界
vector<vector<bool>> st2(n + 1, vector<bool>(m + 1, false));  // 能到第二组边界

// 第一组边界（左 + 上）启动反向 DFS
for (int i = 1; i <= n; i++) dfs(st1, i, 1);   // 左边界
for (int j = 1; j <= m; j++) dfs(st1, 1, j);   // 上边界

// 第二组边界（右 + 下）启动反向 DFS
for (int i = 1; i <= n; i++) dfs(st2, i, m);   // 右边界
for (int j = 1; j <= m; j++) dfs(st2, n, j);   // 下边界

// 同时为 true 的格子就是答案
for (int i = 1; i <= n; i++) {
    for (int j = 1; j <= m; j++) {
        if (st1[i][j] && st2[i][j]) {
            cout << i - 1 << " " << j - 1 << endl;
        }
    }
}
```

### DFS 实现

```cpp
void dfs(vector<vector<bool>>& st, int x, int y) {
    if (st[x][y]) return;         // 已访问
    st[x][y] = true;

    for (int i = 0; i < 4; i++) {
        int xx = x + dx[i], yy = y + dy[i];
        if (xx < 1 || xx > n || yy < 1 || yy > m) continue;
        if (grid[xx][yy] < grid[x][y]) continue;  // ⚠️ 反向：只往 ≥ 当前高度走
        dfs(st, xx, yy);
    }
}
```

---

## 图解

```
边界分组:
  第一组（st1）= 左 + 上
  第二组（st2）= 右 + 下

矩阵:
  1 3 1 2 4     ← 左边界属于 st1
  1 2 1 3 2
  2 4 7 2 1
  4 5 6 1 1
  1 4 1 2 1
  ↑         ↑
st1       st2

st1 从左边和上边反向 DFS，标记所有能沿着 ≥ 路径走到边界的格子
st2 从右边和下边反向 DFS，标记所有能沿着 ≥ 路径走到边界的格子

交集的格子 = 水既能流到第一组也能流到第二组
```

---

## 暴力 vs 反向 DFS

| | 暴力 | 反向 DFS |
|------|------|------|
| 思路 | 每个格子出发找边界 | 从边界出发覆盖格子 |
| DFS 次数 | n×m 次 | 2×(n+m) 次 |
| 复杂度 | O((nm)²) | O(nm) |
| 方向 | 正向（高→低） | **反向（低→高）** |
| 判断 | `grid[xx][yy] <= grid[x][y]` | `grid[xx][yy] >= grid[x][y]` |

---

## ⚠️ 关键坑点

### 1. 反向搜索的不等号方向（最重要）

```cpp
// 正向 DFS（从格子出发找边界）:
if (grid[xx][yy] > grid[x][y]) continue;  // 不往高处流

// 反向 DFS（从边界出发逆流）:
if (grid[xx][yy] < grid[x][y]) continue;  // 不往低处走
```

正向是水往下流（≤），反向是逆流往上走（≥）。**不等号方向要反过来**，这是最容易写错的地方。

### 2. 对比孤岛那题的"反向思维"

孤岛是"淹没边缘陆地，剩下的是孤岛"，本座是"从边界出发标记可达格"，本质都是**从边界启动搜索**。这是图论中处理"是否能到达边界"类问题的标准套路。

### 3. 先判越界，再判高度

```cpp
if (xx < 1 || xx > n || yy < 1 || yy > m) continue;  // 先越界
if (grid[xx][yy] < grid[x][y]) continue;              // 再高度
```

顺序不能换——先判高度再判越界的话，越界时 `grid[xx][yy]` 直接段错误。

---

## 完整代码模板

```cpp
#include <bits/stdc++.h>
using namespace std;

int n, m;
vector<vector<int>> grid;
int dx[4] = {0, 0, 1, -1};
int dy[4] = {1, -1, 0, 0};

void dfs(vector<vector<bool>>& st, int x, int y) {
    if (st[x][y]) return;
    st[x][y] = true;

    for (int i = 0; i < 4; i++) {
        int xx = x + dx[i], yy = y + dy[i];
        if (xx < 1 || xx > n || yy < 1 || yy > m) continue;
        if (grid[xx][yy] < grid[x][y]) continue;  // 反向：逆流而上
        dfs(st, xx, yy);
    }
}

int main() {
    ios::sync_with_stdio(0);
    cin.tie(nullptr);

    cin >> n >> m;
    grid.assign(n + 1, vector<int>(m + 1, 0));
    for (int i = 1; i <= n; i++)
        for (int j = 1; j <= m; j++)
            cin >> grid[i][j];

    vector<vector<bool>> st1(n + 1, vector<bool>(m + 1, false));
    vector<vector<bool>> st2(n + 1, vector<bool>(m + 1, false));

    // st1: 从左、上边界反向 DFS
    for (int i = 1; i <= n; i++) dfs(st1, i, 1);
    for (int j = 1; j <= m; j++) dfs(st1, 1, j);

    // st2: 从右、下边界反向 DFS
    for (int i = 1; i <= n; i++) dfs(st2, i, m);
    for (int j = 1; j <= m; j++) dfs(st2, n, j);

    for (int i = 1; i <= n; i++)
        for (int j = 1; j <= m; j++)
            if (st1[i][j] && st2[i][j])
                cout << i - 1 << " " << j - 1 << endl;
}
```

---

## 总结

| 要点 | 说明 |
|------|------|
| 暴力问题 | 每个格子一次 DFS，O((nm)²) 超时 |
| 反向思维 | 从边界出发，两次 DFS 覆盖全图 |
| **核心细节** | 反向搜索不等号反转：`>=` 代替 `<=` |
| 两组边界 | st1=左+上，st2=右+下 |
| 答案 | `st1[i][j] && st2[i][j]` |
| 和孤岛的关系 | 都是从边界启动搜索的套路 |
