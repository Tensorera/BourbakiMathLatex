## 题面

¶ 设 A 是一个环；对每个整数 $n \geqslant 1$ ，把 $\mathbf{A}^{n}$ 典范地等同于 $\mathbf{A}^{(\mathbf{N})}$ 的由指标 $\geqslant n$ 的坐标为 0 的元素组成的子模，并用 $\mathbf{A}_{n}^{\prime}$ 记补子模，它由指标 $<n$ 的坐标为 0 的元素组成。每个自同态 $u \in \mathbf{GL}_{n}(\mathbf{A})$ 等同于 $\mathbf{A}^{(\mathbf{N})}$ 的这样一个自同构：它在 $\mathbf{A}^{n}$ 上的限制是 $u$ ，在 $\mathbf{A}_{n}^{\prime}$ 上的限制是恒等映射，于是 $\mathbf{GL}_{n}(\mathbf{A})$ 被等同于 $\mathbf{GL}(\mathbf{A}^{(\mathbf{N})})$ 的一个子群；用 F 记 $\mathbf{GL}(\mathbf{A}^{(\mathbf{N})})$ 的由诸 $\mathbf{GL}_{n}(\mathbf{A})$ 的并集组成的子群，换言之，即除有限个外使 $\mathbf{A}^{(\mathbf{N})}$ 的典范基的元素都不变的子群（参见习题 12）。

设 $\mathbf{T}_n$ 是 $\mathbf{GL}_n(\mathbf{A})$ 的由诸 $\mathrm{B}_{ij}(\lambda)$ （对 $0 \leqslant i < n$ , $0 \leqslant j < n$ , $i \neq j$ , $\lambda \in \mathbf{A}$ ，第 13 号）生成的子群，并令 $\mathbf{T}$ 为 $\mathbf{F}$ 的由诸 $\mathbf{T}_n$ 的并集组成的子群。

(a) 证明对 $n \geqslant 3$ ， $T_n$ 等于其换位子群。

(b) 设 $a, b$ 是 $A$ 的两个可逆元素。证明

$$
\left( \begin{array}{c c} a b & 0 \\ 0 & 1 \end{array} \right) = P \left( \begin{array}{c c} a & 0 \\ 0 & b \end{array} \right) Q \quad \text { and } \quad \left( \begin{array}{c c} a & 0 \\ 0 & b \end{array} \right) = P ^ {\prime} \left( \begin{array}{c c} b & 0 \\ 0 & a \end{array} \right) Q ^ {\prime}
$$

其中 $P, Q, P', Q'$ 属于 $T_2$ 。由此推出，矩阵 $\begin{pmatrix} aba^{-1}b^{-1} & 0 \\ 0 & 1\end{pmatrix}$ 属于 $T_2$ 。

(c) 由 (b) 推出， $\mathbf{GL}_{n}(\mathbf{A})$ 的换位子群包含在 $T_{2n}$ 中（在 (b) 中把 A 换成 $\mathbf{M}_{n}(\mathbf{A})$ ）。（利用 (a)）得出结论：F 的换位子群等于 T。

## 解答

记 $e_{ij}(a)=I+aE_{ij}$ 为初等矩阵，这里 $E_{ij}$ 是矩阵单位。

**(a)** 当 $i,j,k$ 两两不同，直接相乘可得 $[e_{ik}(a),e_{kj}(1)]=e_{ij}(a)$。若 $n\ge3$，每个生成元均有这样的表达，故 $T_n=[T_n,T_n]$。

**(b)** 对单位 $u$，三初等矩阵的乘积

$$
w(u)=e_{12}(u)e_{21}(-u^{-1})e_{12}(u)
=\begin{pmatrix}0&u\\-u^{-1}&0\end{pmatrix}
$$

属于 $T_2$，故 $\operatorname{diag}(u,u^{-1})=w(u)w(-1)$ 也属于 $T_2$。右乘 $\operatorname{diag}(b,b^{-1})$ 将 $\operatorname{diag}(a,b)$ 变为 $\operatorname{diag}(ab,1)$。以 $w(1)$ 共轭则交换两个对角块。这给出题求的 $P,Q,P',Q'$。合起来可写 $\operatorname{diag}(ab,1)=P_0\operatorname{diag}(ba,1)Q_0$，其中 $P_0,Q_0\in T_2$。可逆对角矩阵共轭任何初等矩阵仍是同位置的初等矩阵，故右乘 $\operatorname{diag}(ba,1)^{-1}$ 后得到 $\operatorname{diag}(aba^{-1}b^{-1},1)\in T_2$。

**(c)** 以 $M_n(A)$ 代替 $A$ 应用 (b)，将两个 $n$ 阶可逆矩阵的换位子稳定到 $2n$ 阶即属于块初等群。每个块初等矩阵又是通常的初等矩阵之积，因为对应的 $n^2$ 个位置两两乘积为零。因此 $[\operatorname{GL}_n(A),\operatorname{GL}_n(A)]\subseteq T_{2n}$。$F$ 中任一对元素位于某个同一有限级，故 $[F,F]\subseteq T$。反过来，任一 $T_n$ 的生成元在至少三阶的级别由 (a) 是换位子，故 $T\subseteq[F,F]$。

---
