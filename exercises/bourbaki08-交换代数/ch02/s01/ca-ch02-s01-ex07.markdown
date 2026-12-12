## 题面

**第 7 题**

设 $\mathbf{A} = \prod_{i=1}^{n} \mathbf{A}_i$ 是一个有限环族的积，诸 $\mathbf{A}_i$ 典范地等同于 $\mathbf{A}$ 的理想。设 $\mathbf{B}$ 是 $\mathbf{A}$ 的一个子环，使得 $\operatorname{pr}_i \mathbf{B} = \mathbf{A}_i$ （对 $1 \leqslant i \leqslant n$ ）。

**(a)** 证明若诸 $\mathbf{A}_i$ 是 Noether 环（相应地，Artin 环），则 B 是 Noether 环（相应地，Artin 环）（参见《代数》第 VIII 章 § 2 习题 12）。

**(b)** 设 $n_{i}$ 是 B 的理想，即 $pr_{i}$ 在 B 上的限制的核。证明 B 的每个素理想 p 都含于某个 $n_{i}$ 之中（利用命题 1）；推出对这个指标 i，$pr_{i}$ $p \neq A_{i}$ 。证明若每个 $A_{i}$ 只含有限多个（$k_{i}$ 个）极大理想，则 B 至多含 $\sum_{i=1}^{n} k_{i}$ 个极大理想。

**(c)** 设 $\Re(A)$ 、$\Re(B)$ 分别是 $A$ 与 $B$ 的 Jacobson 根。证明 $\Re(B) = B \cap \Re(A)$ 。若每个 $A_i$ 只含有限多个极大理想，证明对每个整数 $k > 1$ ，有 $\mathrm{pr}_i((\Re(B))^k) = (\Re(A_i))^k$ （对所有 $i$ ） ，并且 $(\Re(B))^k = (\Re(A))^k \cap B$ （把 $\Re(B)$ 写成互异极大理想之积，并注意若 $m$ 是 $B$ 的极大理想且 $\mathrm{pr}_i(m) = m_i$ 是 $A_i$ 的极大理想，则 $\mathrm{pr}_i(m^k) = m_i^k$ ）。

## 解答

**(a)** 将 $A_i$ 通过满射 $\operatorname{pr}_i:B\to A_i$ 看作 $B$-模；其 $B$-子模恰为 $A_i$ 的理想。故若各 $A_i$ 是 Noether（或 Artin）环，有限直和 $A=\bigoplus_i A_i$ 是 Noether（或 Artin） $B$-模。它的子模 $B$ 也有相应链条件，故 $B$ 有所求环性质。

**(b)** 正确的包含方向是存在 $i$ 使 $\mathfrak n_i\subseteq\mathfrak p$。事实上 $\bigcap_i\mathfrak n_i=0$，所以 $\prod_i\mathfrak n_i\subseteq\mathfrak p$，由素性得上述包含。于是 $\mathfrak p$ 是 $A_i$ 的一个真素理想的逆像，尤其其像不等于 $A_i$。对极大理想同样成立，而每个 $A_i$ 的极大理想给出一个极大理想逆像。故不同极大理想的总数不超过 $\sum_i k_i$。

**(c)** 上述描述给出 $J(B)=\bigcap_{i,\mathfrak m_i}\operatorname{pr}_i^{-1}(\mathfrak m_i)=B\cap J(A)$，其中 $J$ 表示 Jacobson 根。若极大理想只有有限个，它们两两互素，故 $J(B)$ 等于这些互异理想之积。对任意极大理想 $\mathfrak m$，$\operatorname{pr}_i(\mathfrak m)$ 要么是 $A_i$ 的极大理想（当 $\mathfrak n_i\subseteq\mathfrak m$），要么等于 $A_i$（当 $\mathfrak m+\mathfrak n_i=B$）。前一种对应一一覆盖 $A_i$ 的所有极大理想。映射保持理想乘积，于是 $\operatorname{pr}_i(J(B)^k)=J(A_i)^k$。

最后一个等式一般不成立，只有 $J(B)^k\subseteq B\cap J(A)^k$ 总成立。取域 $k_0$，置 $R=k_0[t]/(t^3)$、$A=R\times R$，并取
$$
B=\{(f,g)\in R\times R:f\equiv g\pmod{t^2}\}.
$$
两个投影均满，$R$ 只有一个极大理想。$J(B)$ 的元素两坐标常数项为零，且一次项系数相同，所以 $J(B)^2=k_0(t^2,t^2)$。然而 $(t^2,0)\in B\cap J(A)^2$，不在 $J(B)^2$ 中。

---
