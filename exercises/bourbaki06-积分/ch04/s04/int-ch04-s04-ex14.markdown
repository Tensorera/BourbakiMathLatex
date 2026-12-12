## 题面

设 $(\mathbf{A}_n)$ 是一个可积集序列，使得 $\sum_{n} \mu(\mathbf{A}_n) < +\infty$。对每个整数 $k$，设 $\mathbf{G}_k$ 是由 $x \in X$ 组成的集，其中 $x \in \mathbf{A}_n$ 至少对 $k$ 个值 $n$ 成立；试证：$\mathbf{G}_k$ 可积，且 $k \cdot \mu(\mathbf{G}_k) \leqslant \sum_{n} \mu(\mathbf{A}_n)$。

## 解答

取正测度 $\mu$ 与正整数 $k$。非负函数 $S=\sum_n\mathbf 1_{A_n}$ 可积，因为其有限部分和递增，积分上界为 $\sum_n\mu(A_n)<\infty$。集合 $G_k=\{S\ge k\}$ 可测，且 $k\mathbf 1_{G_k}\le S$，所以它可积且
\[
k\mu(G_k)\le \int S\,d\mu=\sum_n\mu(A_n).
\]
题面“每个整数”应理解为 $k\ge1$；例如在实直线勒贝格测度下取全部 $A_n=\varnothing$，$G_0=X$ 不可积。正性也为该估计的前提。

---
