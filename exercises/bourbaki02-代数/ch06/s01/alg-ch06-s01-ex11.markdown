## 题面

设 $(x_{i})$ 是格序群 G 的 n 个元素组成的族；对每个整数 k $(0 \leqslant k \leqslant n)$ ，设 $d_{k}$ （相应地 $m_{k}$ ）表示 $\binom{n}{k}$ 个具有互不相同指标的 k 项 $x_{i}$ 之和的下确界（相应地，上确界）。证明 $d_{k} + m_{n-k} = x_{1} + x_{2} + \cdots + x_{n}$ 。

## 解答

令 $s=\sum_{i=1}^n x_i$。从每个 $k$ 元指标集 $I$ 取补集 $I^c$，得到 $s-\sum_{i\in I}x_i=\sum_{i\in I^c}x_i$。映射 $u\mapsto s-u$ 反转序，故 $s-d_k$ 是这些补集和的上确界，即 $m_{n-k}$。$k=0,n$ 时同样成立，空和取零。

---
