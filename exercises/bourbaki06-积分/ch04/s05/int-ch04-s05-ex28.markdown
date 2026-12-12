## 题面

设 X 是局部紧空间，$\mu$ 是 X 上的正测度，P 是形如 $f \geqslant 0$（有限或非有限）的数值函数（定义在 X 上且 $\mu$ -可测）所成的集。设 $\lambda$ 是定义在 P 上、取值 $\geqslant 0$（有限或非有限）的函数，它正齐次、递增且凸（参见第一章第 1 号），此外还满足：$1^{\circ} \lambda(f) = 0$ 对每个 $\mu$ -可忽略函数 $f \geqslant 0$ 成立；$2^{\circ}$ 对 P 中函数的每个递增序列 $(f_{n})$，有 $\lambda(\sup f_{n}) = \sup_{n} \lambda(f_{n})$。对每个 Banach 空间 F，用 $L_{F}^{\lambda}$ 表示 X 到 F 的 $\mu$ -可测映射 f（使 $\lambda(|\mathbf{f}|)$ 有限者）所成的集。证明 $\lambda(|\mathbf{f}|)$ 是 $L_{F}^{\lambda}$ 上的一个半范数，且 $L_{F}^{\lambda}$ 对由此半范数定义的拓扑是完备的。

## 解答

正齐次与凸性给 $\lambda(u+v)\le\lambda(u)+\lambda(v)$（先对中点应用凸性，再乘二）。由单调性及 $\|f+g\|\le\|f\|+\|g\|$，$L_F^\lambda$ 对加法封闭且满足三角不等式；标量齐次及零函数值零由假设。因此 $N(f)=\lambda(\|f\|)$ 为半范数。

设 $(f_n)$ 为 $N$-柯西列，取子列 $(f_{n_k})$ 使 $\sum_k N(f_{n_{k+1}}-f_{n_k})<\infty$。令
\[
u=\sum_k\|f_{n_{k+1}}-f_{n_k}\|,\qquad E=\{u=+\infty\}.
\]
由次可加及从下连续性，$\lambda(u)$ 有限。因为 $m\mathbf 1_E\le u$ 对所有 $m$ 成立，$\lambda(\mathbf 1_E)=0$，再取递增极限得 $\lambda(+\infty\mathbf 1_E)=0$，即使 $E$ 不一定是 $\mu$-零测集。在 $X\setminus E$ 上，子列的差分绝对可和，由 $F$ 完备得到点态极限 $f$；在 $E$ 上令 $f=0$。它可测，因为是可测映射 $f_{n_k}\mathbf 1_{X\setminus E}$ 的逐点极限。

对每个 $k$，
\[
\|f-f_{n_k}\|\le\sum_{j\ge k}\|f_{n_{j+1}}-f_{n_j}\|+\infty\mathbf 1_E .
\]
对右端作有限部分和再用从下连续，可得 $N(f-f_{n_k})\le\sum_{j\ge k}N(f_{n_{j+1}}-f_{n_j})\to0$。于是 $N(f)$ 有限，子列收敛，且原柯西列也收敛到 $f$。半范数空间的分离商可度量化，所以这给出所需完备性。条件 $1^\circ$ 另外保证修改 $\mu$-零测集不改变该半范数。

---
