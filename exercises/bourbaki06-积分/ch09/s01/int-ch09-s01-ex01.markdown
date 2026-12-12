## 题面

设 $\mathbf{T}$ 是一个集合，$p$ 是 $\mathbf{T}$ 上的负荷。对于 $\mathbf{A}$ 的每个子集 $\mathbf{T}$，置 $p(\mathbf{A}) = p(\varphi_{\mathbf{A}})$。

**a)** 当 A 包含于 B 时，$p(A) \leqslant p(B)$。

**b)** 对于 $(\mathbf{A}_n)$ 的任意有限或无限子集序列 $\mathbf{T}$，有 $p(\bigcup \mathbf{A}_n) \leqslant \sum p(\mathbf{A}_n)$。

**c)** 对于 T 的任意递增子集序列 $(\mathrm{A}_n)_{n\geqslant 1}$，有 $p\big(\bigcup_{n}\mathrm{A}_{n}\big) = \lim_{n\to \infty}p(\mathrm{A}_n)$。

## 解答

**a)** 若 $A\subset B$，则 $\mathbf1_A\le\mathbf1_B$，由负荷的单调性得结论。

**b)** $\mathbf1_{\bigcup_n A_n}\le\sum_n\mathbf1_{A_n}$。由单调性与次可加性，有限和的负荷不超过各项负荷之和。无限和时，对递增的有限部分和用定义 1(d)，即得可数次可加性，进而得到所求。

**c)** 若 $A_n\uparrow A$，特征函数也逐点递增至 $\mathbf1_A$，故定义 1(d) 给出 $p(A)=\lim_n p(A_n)$。

---
