## 题面

设 $u(\mathbf{X}) = \sum_{n=0}^{\infty} \alpha_n \mathbf{X}^n$ 是交换域 $\mathbf{K}$ 上的一个形式幂级数。

a) 要使 u 成为 $\mathbf{K}(\mathbf{X})$ 中的有理分式，必要且充分的是：存在由 K 的元素组成的不全为零的有限序列 $(\lambda_{i})_{1\leq i\leq q}$，以及一个整数 $d\geq0$，使得对所有 $n\geq d$ 有

$$
\lambda_ {1} \alpha_ {n} + \lambda_ {2} \alpha_ {n + 1} + \dots + \lambda_ {q} \alpha_ {n + q - 1} = 0.
$$

b) 令

$$
\mathrm{H} _ {n} ^ {(k)} = \left| \begin{array}{c c c c} \alpha_ {n} & \alpha_ {n + 1} & \dots & \alpha_ {n + k - 1} \\ \alpha_ {n + 1} & \alpha_ {n + 2} & \dots & \alpha_ {n + k} \\ \alpha_ {n + 2} & \alpha_ {n + 3} & \dots & \alpha_ {n + k + 1} \\ \vdots & \vdots & \ddots & \vdots \\ \alpha_ {n + k - 1} & \alpha_ {n + k} & \dots & \alpha_ {n + 2 k - 2} \end{array} \right|
$$

（“汉克尔行列式”）证明：如果 $\mathrm{H}_{d+j}^{(q+1)} = 0$ 且 $\mathrm{H}_{d+j}^{(q)} \neq 0$ 对每个整数 $j \geqslant 0$ 成立，则 $u(\mathbf{X})$ 是一个有理分式（利用 $a$）。

c) 证明恒等式

$$
\mathrm{H} _ {n} ^ {(k)} \mathrm{H} _ {n + 2} ^ {(k)} - \mathrm{H} _ {n} ^ {(k + 1)} \mathrm{H} _ {n + 2} ^ {(k - 1)} = (\mathrm{H} _ {n + 1} ^ {(k)}) ^ {2}
$$

（参见 III，第 639 页，练习 10）。由此推出，如果 $\mathrm{H}_{m+j}^{(k+1)} = 0$ 对 $0 \leqslant j \leqslant r-1$ 成立，则 $r$ 个行列式 $\mathrm{H}_{m+j}^{(k)}$ （其中 $1 \leqslant j \leqslant r$）要么全为零，要么全不为零。

$d$）由 $b$）和 $c$）推出，要使 $u(\mathbf{X})$ 是有理分式，必要且充分的是存在两个整数 $d$ 和 $q$，使得 $\mathrm{H}_{d + j}^{(q + 1)} = 0$ 对所有整数 $j\geqslant 0$ 成立

e) 设 $k$ 是 $\mathbf{K}$ 的一个子域，并把 $\mathbf{K}(\mathbf{X})$ , $k(\mathbf{X})$ 和 $k[[\mathbf{X}]]$ 与 $\mathbf{K}((\mathbf{X}))$ 的子环等同起来。证明 $k[[\mathbf{X}]] \cap \mathbf{K}(\mathbf{X}) = k[[\mathbf{X}]] \cap k(\mathbf{X})$ 。

## 解答

**(a)** 若 $u=P/Q$，其中 $P,Q\in K[X]$、$Q\ne0$，则 $Qu=P$ 的高次系数都为零。写 $Q=\sum_{i=1}^q\lambda_iX^{q-i}$，则 $Qu$ 的 $X^{n+q-1}$ 系数正是所给线性组合，故它从某个 $n$ 起为零。反过来，若所给递推成立，取这个非零多项式 $Q$，则 $Qu$ 从 $X^{d+q-1}$ 起的系数都为零，因而 $Qu\in K[X]$。所以 $u$ 是有理分式。

**(b)** 设 $q\ge1$。对每个 $n\ge d$，由 $H_n^{(q)}\ne0$ 可唯一确定系数 $b_{0,n},\ldots,b_{q-1,n}$，使
$$
\alpha_{n+i+q}=\sum_{j=0}^{q-1}b_{j,n}\alpha_{n+i+j}
\qquad (0\le i<q).
$$
因为 $H_n^{(q+1)}=0$，在其矩阵中用最后一列减去前 $q$ 列的这一线性组合，可知同一个等式对 $i=q$ 也成立。故 $b_{j,n}$ 和 $b_{j,n+1}$ 都满足从下标 $n+1$ 起的同一组 $q$ 个方程。由 $H_{n+1}^{(q)}\ne0$，两组系数相等。这样就得到了 (a) 所需的固定递推。若 $q=0$，条件直接说明 $\alpha_n=0$（$n\ge d$）。

**(c)** 对阶数为 $k+1$ 的汉克尔矩阵应用行列式的 Desnanot–Jacobi 恒等式（第 III 章第 639 页习题 10）。全矩阵和删去首尾行列后的矩阵的行列式分别为 $H_n^{(k+1)}$ 和 $H_{n+2}^{(k-1)}$，其中 $H_n^{(0)}=1$。分别删去末行末列、首行首列所得为 $H_n^{(k)}$、$H_{n+2}^{(k)}$。两种分别删去一首一尾的交叉子式均为 $H_{n+1}^{(k)}$，代入即得所给恒等式。

令 $h_j=H_{m+j}^{(k)}$。在题设下有 $h_jh_{j+2}=h_{j+1}^2$（$0\le j<r$）。若某个 $h_i$（$1\le i\le r$）非零，此等式迫使它的相邻项非零，继而逐项推出 $h_1,\ldots,h_r$ 均非零。若无这样的 $h_i$，则它们全为零。

**(d)** 若 $u$ 有理，由 (a) 取一个长度为 $q$ 的非平凡递推。对于 $n\ge d$，阶数 $q+1$ 的汉克尔矩阵的前 $q$ 列按该递推线性相关，故其行列式为零。反之，设题中消失条件成立，并对所有满足条件的 $(d,q)$ 取最小的 $q\ge0$。若 $q=0$，则 $\alpha_n$ 最终全零。若 $q>0$，由 (c) 对任意长度的区间应用其结论，数列 $H_{d+1}^{(q)},H_{d+2}^{(q)},\ldots$ 要么全零，要么全非零。前者与 $q$ 的最小性矛盾。于是把 $d$ 换为 $d+1$ 后，(b) 的假设成立，故 $u$ 有理。

**(e)** 设 $u\in k[[X]]\cap K(X)$，则由 (d) 有一组汉克尔行列式从某个下标起全为零。它们由 $k$ 中的系数构成，故在 $k$ 中同样为零。再在 $k$ 上应用 (d)，得 $u\in k(X)$。反向包含由 $k\subset K$ 立即得到。

---
