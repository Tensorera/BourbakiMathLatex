## 题面

设 $\mathbf{C}$ 是一个主理想整环。考虑由 $m$ 个«线性同余式»组成的方程组 $\sum_{j=1}^{n} \alpha_{ij} \xi_j \equiv \beta_i (\bmod \alpha)$ ，其中系数、右端项以及元素 $\alpha$ 都属于 C，且 $\alpha$ 非零；设 $A$ 表示矩阵 $(\alpha_{ij})$ ，设 $B$ 表示通过添加列 $(\beta_i)$ 扩充 A 而得到的矩阵，并设 $\delta_k$ （相应地 $\delta_k'$ ) 为 $k$ 阶子式（$A$ 的，相应地 $B$ 的）的一个最大公因子。则该方程组在 $\mathbf{C}^n$ 中至少有一个解，当且仅当：$a)$ 若 $m \leqslant n$ ，$\alpha^m$ , $\alpha^{m-1}\delta_1$ , …, $\alpha\delta_{m-1}$ , $\delta_m$ 的一个最大公因子等于 $\alpha^m$ , $\alpha^{m-1}\delta_1'$ , …, $\alpha\delta_{m-1}'$ , $\delta_m'$ 的一个最大公因子；

b) 若 $m > n$ ，$\alpha^{n+1}$ , $\alpha^n \delta_1, \ldots, \alpha \delta_n$ 的一个最大公因子等于 $\alpha^{n+1}$ , $\alpha^n \delta_1', \ldots, \delta_{n+1}'$ 的一个最大公因子。

将线性同余式方程组化为线性方程组，并利用习题 18。

## 解答

引入 $m$ 个新未知元，把同余式写成矩阵为 $[A\mid\alpha I_m]$ 的等式组。该矩阵及其增广矩阵 $[B\mid\alpha I_m]$ 都有满行秩。选一个 $m$ 阶子式，若选了 $k$ 个 $A$ 列，其余 $m-k$ 列来自 $\alpha I_m$，沿后者展开就得到 $\pm\alpha^{m-k}$ 乘相应的 $k$ 阶子式。反之，对每个 $k$ 阶子式添加不在其行集的单位列，都可这样得到。故最大行列式因子是所有 $\alpha^{m-k}\delta_k$（$0\le k\le\min(m,n)$，$\delta_0=1$）的最大公因子；对增广矩阵改用 $\delta_k'$ 和 $n+1$。由习题 18 比较这两理想。若 $m\le n$，正得 a)；若 $m>n$，两列共同提出 $\alpha^{m-n-1}$，约去即得 b)。

---
