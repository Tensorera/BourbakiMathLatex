## 题面

设 $\mathbf{T}$ 是一个集合，$p$ 是 $\mathbf{T}$ 上的负荷。对于 $(f_n)_{n\geqslant 1}$ 中元素的每个序列 $\mathcal{F}_{+}(\mathbf{T})$，有 $p(\liminf_{n\to \infty}f_n)\leqslant \liminf_{n\to \infty}p(f_n)$。

## 解答

令 $g_n=\inf_{k\ge n}f_k$，则 $g_n\uparrow\liminf_k f_k$。由于对 $k\ge n$ 有 $g_n\le f_k$，单调性给出 $p(g_n)\le\inf_{k\ge n}p(f_k)$。由定义 1(d) 取极限，得到所求 Fatou 不等式。

---
