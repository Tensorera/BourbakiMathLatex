## 题面

设 $\mathbf{K}$ 是特征为 $p > 0$ 的域，$\mathbf{E}$ 是 $\mathbf{K}$ 的一个可分扩张，$\mathbf{B}$ 是一个 $p$ -基（$\mathbf{E}$ 在 $\mathbf{K}(\mathbf{E}^p)$ 上的）。

a) 证明 B 在 K 上是代数自由的（考虑 B 的元素之间次数最低的一个代数关系，并将其中出现的变元的次数写成 $kp + h$ 的形式，其中 $0 \leqslant h \leqslant p - 1$ ）。由此推出：若 tr. $\deg_{K}E < +\infty$ ，则 E 在 K 上的不完全度至多等于 tr. $\deg_{K}E$ 。

b) 证明 E 在 K(B) 上是可分的且相对完美的。

## 解答

**a)** 若有限多个互异 $b_1,\ldots,b_m\in B$ 有关系，取总次数最小的非零关系多项式 $P\in K[X_1,\ldots,X_m]$。按各指数模 $p$ 的余数分组，写成
$$
P(X)=\sum_{0\le h_i<p}X^h Q_h(X_1^p,\ldots,X_m^p).
$$
代入 $b_i$，$p$-无关性给出每个 $Q_h(b_1^p,\ldots,b_m^p)=0$。固定一个非零 $Q_h$，按 $K/K^p$ 的向量空间基展开其系数，即 $Q_h=\sum_\lambda u_\lambda R_\lambda$，$R_\lambda\in K^p[X]$。由于 $K$ 与 $E^p$ 在 $K^p$ 上线性不相交，每个 $R_\lambda(b_1^p,\ldots,b_m^p)$ 都为零。从非零的 $R_\lambda$ 的系数中取 $p$ 次根，得到一个非零关系，次数至多为 $\deg(P)/p<\deg P$，矛盾。因此 $B$ 代数无关，其基数不超过超越次数。

**b)** 由生成性 $E=K(B)(E^p)$，故相对完全。设 $(u_\lambda)$ 为 $K/K^p$ 的基。由 a) 对有理函数域取 $p$ 次幂，可得 $u_\lambda B^h$ 组成 $K(B)/K^p(B^p)$ 的基，其中 $h$ 是有限支撑、各指数小于 $p$ 的指数族。具体说，先取 $K K^p(B^p)/K^p(B^p)$ 的基 $(u_\lambda)$，再取 $K(B)/K(B^p)$ 的单项式基。若有这些基元在 $E^p$ 上的线性关系，将其按 $B^h$ 分组，由 $p$-无关性各组系数为零，再用 $(u_\lambda)$ 在 $E^p$ 上无关，原系数全为零。因此 $K(B)$ 与 $E^p$ 在 $K(B)^p$ 上线性不相交，$E/K(B)$ 可分。

---
