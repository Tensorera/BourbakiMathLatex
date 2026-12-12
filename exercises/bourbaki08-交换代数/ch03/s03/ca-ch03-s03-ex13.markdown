## 题面

**第 13 题**

设 A 为极大理想为 m 的 Noether 局部环，B 为满足 $A \subset B \subset \hat{A}$ 的环。假设 B 是极大理想为 n 的 Noether 局部环（习题 14）。

**(a)** 证明 $\mathfrak{n} = \mathbf{B} \cap \hat{\mathfrak{m}}$ 且 $\mathbf{B} = \mathbf{A} + \mathfrak{n}$。若进一步 $\mathfrak{n}^2 = \mathbf{B} \cap \hat{\mathfrak{m}}^2$，则 $\mathfrak{n} = \mathbf{B}\mathfrak{m}$（注意此时 $\mathfrak{n} = \mathbf{B}\mathfrak{m} + \mathfrak{n}^2$）。

**(b)** 设 K 为交换域，C 为多项式环 K[X]，p 为素理想 CX，A 为局部环 $C_{p}$（它是 Noether 环），m 为其极大理想；完备化 $\hat{A}$ 被识别为形式幂级数环 K[[X]]（第 4 节，命题 8）。设 $u = u(X)$ 为 $\hat{A}$ 中关于有理函数域 K(X) 超越的元素（参见~代数，第 V 章，第 5 节，习题 13，或实变函数，第 III 章，第 1 节，习题 14 (a)），且无常数项；令 B 为 $\hat{A}$ 的由下列商组成的子环

$$
\mathrm{P} (\mathrm{X}, u (\mathrm{X})) / \mathrm{Q} (\mathrm{X}, u (\mathrm{X})),
$$

其中 P 和 Q 是 K[X, Y] 中满足 Q(0, 0) ≠ 0 的多项式。证明 B 是包含 A 的 Noether 局部环，其极大理想 n 由 X 和 u(X) 生成；但 B 上的 n-进拓扑严格粗于 m-进拓扑。

**(c)** 在 (b) 的相同定义下，令 $\mathbf{B}'$ 为由 $\mathbf{B}$ 和 $\mathbf{A}$ 生成的 $u(\mathbf{X})$ 的子环；证明 $\mathbf{B}'$ 不是局部环（注意 $\mathbf{B}' \cap \mathfrak{n}$ 是 $\mathbf{B}'$ 的极大理想，但 $\mathbf{B}'$ 中存在既不可逆于 $\mathbf{B}'$ 又不属于 $\mathbf{B}' \cap \mathfrak{n}$ 的元素）。

## 解答

**(a)** $B\to\hat A/\hat{\mathfrak m}=A/\mathfrak m$ 满射，因为 $A\subseteq B$，其核为 $B\cap\hat{\mathfrak m}$，遂是 $B$ 的唯一极大理想 $\mathfrak n$。满射还表明 $B=A+\mathfrak n$。若有给定的平方等式，对 $b\in\mathfrak n$，可取 $a\in\mathfrak m$ 使 $a,b$ 在 $\hat{\mathfrak m}/\hat{\mathfrak m}^2$ 中像相同，由完备化的低次商识别。故 $b-a\in\mathfrak n^2$，得到 $\mathfrak n=B\mathfrak m+\mathfrak n^2$。对有限生成 $B$ 模 $\mathfrak n/B\mathfrak m$ 用 Nakayama，得 $\mathfrak n=B\mathfrak m$。

**(b)** 代入 $Y\mapsto u(X)$ 由于超越性单射，并把 $K[X,Y]_{(X,Y)}$ 同构到 $B$，所以 $B$ Noether 局部、包含 $A$，且 $\mathfrak n=(X,u)B$。它的 $\mathfrak n$-进拓扑比从 $K[[X]]$ 诱导的 $X$-进拓扑粗，因为 $\mathfrak n^k\subseteq X^kK[[X]]$。若 $P_j(X)$ 是 $u$ 的前 $j$ 次截断，则 $u-P_j$ 在诱导拓扑趋零，但在 $B$ 的表示中 $Y-P_j(X)$ 的 $Y$ 一次系数为 $1$，故始终不在 $\mathfrak n^2$。所以严格较粗。若把题中的 $\mathfrak m$-进拓扑读为由 $\mathfrak mB=(X)B$ 定义的内在拓扑，仍严格较细，因为 $\mathfrak n^k$ 中的 $u^k$ 不在 $XB$。

**(c)** 英文原文所定义的子环是 $B'=A[u]$，即 $B$ 中由 $A$ 与 $u$ 生成者。超越性给出 $B'\simeq A[Y]$。$(X,Y)$ 在 $B'$ 中是极大理想，因为商为 $K$，但 $1+Y$ 不在其中且不是单位：在整环 $A$ 上，正次数多项式没有多项式逆。所以 $B'$ 非局部。

---
