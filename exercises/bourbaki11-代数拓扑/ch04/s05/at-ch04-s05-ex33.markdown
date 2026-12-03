## 题面

**(6)** 设 L 是 $\mathbf{R}^3$ 的子空间，定义见练习 23，其中取 $u = (1 - i)/\sqrt{2}$ 和 $v = (1 + i)/\sqrt{2}$。令 $a$、$r$ 是满足 $0 < 2r < a < 1 - 2r$ 的实数。置 $p_1 = (0, -a)$、$p_2 = (0, 0)$、$p_3 = (0, a)$；$q_1 = (-1, -a)$、$q_2 = (-1, 0)$、$q_3 = (-1, a)$；$q_1' = (1, -a)$、$q_2' = (1, 0)$、$q_3' = (1, a)$。令 K 为集合 $p_1 + rL$、$p_2 + rL$、$p_3 + rL$ 与线段 $[q_1, p_1 - rv]$、$[q_2, p_2 - ru]$、$[q_3, p_3 - ru]$、$[q_1', p_1 + ru]$、$[q_2', p_3 + ru]$、$[q_3', p_3 + rv]$ 的并。

令 $(x_{n})_{n\in \mathbf{Z}}$ 是严格递增的实数族，满足 $\lim_{n\to -\infty}x_n = -1$ 且 $\lim_{n\to +\infty}x_n = 1$；对 $n\in \mathbf{Z}$，置 $z_{n} = y_{n} = 1 - |x_{n}|$。对 $n\in \mathbf{Z}$，令 $f_{n}$ 为从 $[-1,1]^{3}$ 到 $\mathbf{R}^3$ 的映射，由下式给出：

$$
f _ {n} (x, y, z) = \frac {1 - x}{2} (x _ {n}, y y _ {n}, z z _ {n}) + \frac {1 + x}{2} (x _ {n + 1}, y y _ {n + 1}, z z _ {n + 1})
$$

，并置 $A_{n}=f_{n}(K)$ 和 $B_{n}=f_{n}([-1,1]^{3})$。令 A 为族 $(\mathrm{A}_{n})_{n\in\mathbf{Z}}$ 的并。

**a)** 证明 A 同胚于 [0, 1]。

(6) 此例出自 E. ARTIN 与 R. FOX 的文章《三维空间中的一些野胞与球面》，载于《数学年刊》49 (1948)，第 979–990 页。

**b)** 对于每个自然整数 $m$，置

$$
\mathrm{A} _ {m} ^ {\prime} = \bigcup_ {n <   - m} \mathrm{B} _ {n} \cup \bigcup_ {- m \leqslant n \leqslant m} \mathrm{A} _ {m} \cup \bigcup_ {n > m} \mathrm{B} _ {n}.
$$

证明 $R^{3}-A_{m}^{\prime}$ 道路连通，且其基本群由元素 $a_{n}, b_{n}, c_{n}$（其中 $n \in Z$ 且 $-m \leqslant n \leqslant m$）生成，并满足关系 $b_{-m} = c_{-m}a_{-m}$、$c_{n+1}a_{n+1} = c_{n}c_{n+1}$、$c_{n+1}b_{n} = a_{n}c_{n+1}$、$b_{n}c_{n+1} = b_{n+1}b_{n}$（其中 $n \in Z$ 且 $-m \leqslant n < m$）以及 $c_{m}a_{m} = b_{m}$。

**c)** 证明 $R^{3}-A$ 道路连通，且其基本群由元素 $a_{n}, b_{n}, c_{n}$（$n \in Z$）生成，并满足关系

$$
b _ {n} = c _ {n} a _ {n}, \quad c _ {n + 1} a _ {n + 1} = c _ {n} c _ {n + 1}, \quad c _ {n + 1} b _ {n} = a _ {n} c _ {n + 1}, \quad b _ {n} c _ {n + 1} = b _ {n + 1} b _ {n}
$$

当 $n \in Z$ 时。

**d)** 证明存在从 $\pi_1(\mathbf{R}^3 -\mathbf{A})$ 到群 $\mathfrak{S}_5$ 的同态，它把 $c_{n}$ 的道路类映为置换 $(1,2,3,4,5)\mapsto (2,3,4,5,1)$（当 $n$ 为奇数），并映为置换 $(1,2,3,4,5)\mapsto (4,3,5,2,1)$（当 $n$ 为偶数）。推出 $\mathbf{R}^3 -\mathbf{A}$ 不是道路单连通的。

## 解答

---
