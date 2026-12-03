## 题面

设 $\boldsymbol{a}_i = (a_{ij})$ （ $1 \leqslant i \leqslant m$ ，$1 \leqslant j \leqslant n$ ）是 $m$ 个属于 $\mathbf{R}^n$ 的点，又设 $q$ 是一个 $>0$ 的整数。对每个形如 $\boldsymbol{k} = (k_i)$ （ $1 \leqslant i \leqslant m$ ）的点，它属于 $\mathbf{R}^m$ 、具有整数坐标（不全为零）且满足不等式 $0 \leqslant k_i \leqslant q$ ；对这样的点，考虑点 $x_k = (x_{j,k})$ （ $1 \leqslant j \leqslant n$ ），它属于 $\mathbf{R}^n$ ，其所有坐标都属于 [o, i[ ，并且它模 $Z^n$ 同余于 $\sum_{i=1}^{m} k_i a_i$ ，即坐标为

$$
x _ {j, k} = \sum_ {i = 1} ^ {m} k _ {i} a _ {i j} - \left[ \sum_ {i = 1} ^ {m} k _ {i} a _ {i j} \right].
$$

的点。若 $p$ 是使 $q + 1 \geqslant p^{n/m}$ 的最小整数，证明存在两个不同的点 $k, k'$ ，使得 $x_k$ 与 $x_{k'}$ 都属于同一个棱长为 $1/p$ 的立方体（方法与习题 10 相同）。由此推出：存在 $m$ 个不全为零的整数 $p_i$ 以及 $n$ 个整数 $r_j$ （ $1 \leqslant j \leqslant n$ ），使得 $0 \leqslant p_i \leqslant q$ 对 $1 \leqslant i \leqslant m$ 成立，并且

$$
\left| \sum_ {i = 1} ^ {m} p _ {i} a _ {i j} - r _ {j} \right| \leqslant \frac {\mathrm{I}}{p} \quad (\mathrm{I} \leqslant j \leqslant n).
$$

利用这一结果，给出第 1 号命题 2（“抽屉原理”）的另一个证明。

## 解答

---
