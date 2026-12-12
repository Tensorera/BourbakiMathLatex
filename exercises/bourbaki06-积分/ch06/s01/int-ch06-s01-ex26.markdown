## 题面

设 $(f_n)$ 是 $\mu$-可积函数序列，定义在 $\mathbf{T}$ 上，使得对几乎所有 $t \in \mathbf{T}$，$\sup_{n} |f_n(t)| < +\infty$ 且 $\sup_{n} \int |f_n(t)| d\mu(t) = +\infty$。试证存在标量序列 $(c_n)$，使 $\sum_{n} |c_n| < +\infty$ 且 $\sum_{n} c_n f_n$ 不是 $\mu$-可积的（把 Gelfand-Dunford 定理应用于空间 $\mathbf{L}^1(\mathbf{N}) = \mathbf{F}$。）

## 解答

在点值列有界的集之外把所有函数同时置零。若每个 $c\in\ell^1$ 的逐点绝对收敛和 $Uc=\sum_n c_nf_n$ 都可积，则 $U:\ell^1\to L^1(\mu)$ 为处处有定义的线性算子。它的图闭：$c^{(j)}\to c$ 时，对每个 $t$，差值受 $\|c^{(j)}-c\|_1\sup_n|f_n(t)|$ 控制而趋零；如 $Uc^{(j)}$ 还在 $L^1$ 收敛，则有子列几乎处处收敛到同一逐点极限。因此闭图定理使 $U$ 有界，但 $Ue_n=f_n$ 的范数无统一上界，矛盾。

---
