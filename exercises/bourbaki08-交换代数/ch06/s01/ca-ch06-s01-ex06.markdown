## 题面

**第 6 题** ¶

设 R 为环，A 为 R 的子环，使 S = R - A 非空且 S 中两个元素之积属于 S。

**(a)** 设 $a, a'$ 是 $\mathbf{A}$ 中的两个元素，$s, s'$ 是 $S$ 中的两个元素，且 $sa \in \mathbf{A}$、$s'a' \in \mathbf{A}$。证明 $sa', s'a$ 中至少有一个属于 $\mathbf{A}$。由此证明，集合 $p_1$ 由 $a \in \mathbf{A}$ 组成，其中存在 $s \in S$ 使 $sa \in \mathbf{A}$，且它是 $\mathbf{A}$ 的素理想。

**(b)** 证明集合 $\mathfrak{p}_0$ 由 $a \in \mathbf{A}$ 组成，其中 $sa \in \mathbf{A}$ 对所有 $s \in \mathbf{S}$ 成立，且它是 $\mathbf{R}$ 和 $\mathbf{A}$ 的素理想；它是 $\mathbf{R}$ 的最大且包含于 $\mathbf{A}$ 的理想，且 $\mathfrak{p}_0 \subset \mathfrak{p}_1$。

**(c)** 集合 $\mathfrak{n}$ 由 $x \in \mathbb{R}$ 组成，其中存在 $s \in \mathbb{S}$ 使 $sx = 0$，既是 $\mathbb{R}$ 的理想，也是 $\mathbb{A}$ 的理想，且 $\mathfrak{n} \subset \mathfrak{p}_0$。

**(d)** 环 $\mathbf{A}$ 在 $\mathbb{R}$ 中整闭。

**(e)** 若 $\mathbf{R}$ 是域，$\mathbf{A}$ 是 $\mathbf{R}$ 的赋值环，$p_0 = (0)$，且 $p_1$ 是 $\mathbf{A}$ 的极大理想。

## 解答

记 $S=R\setminus A$。它在加上 $A$ 的元素后不变，且依假设对乘积封闭。

**(a)** 若 $sa,s'a'\in A$，则 $(sa')(s'a)=(sa)(s'a')\in A$，所以两交叉乘积不能同时属于 $S$。若 $a,a'$ 各有见证 $s,s'$，这说明其中一个见证能使两者同时乘入 $A$，故也使其和入 $A$。负号及 $A$-倍乘保持该条件，所以 $\mathfrak p_1$ 是理想，且 $1$ 不在其中。若 $ab\in\mathfrak p_1$、$a\notin\mathfrak p_1$，取 $s$ 使 $sab\in A$；此时 $sa\in S$，于是同一个乘积给 $b\in\mathfrak p_1$。故素。

**(b)** $\mathfrak p_0=\{x\in R:xR\subseteq A\}$，因为 $1\in A$，且只需对 $S$ 检查乘入 $A$。故它是 $R$ 中包含于 $A$ 的最大理想。它真，且若 $x,y\notin\mathfrak p_0$，可选 $r,t$ 使 $xr,yt\in S$，从而 $(xy)rt\in S$，所以 $xy\notin\mathfrak p_0$。故为 $R$ 的素理想，收缩到 $A$ 仍素。因 $S$ 非空，$\mathfrak p_0\subseteq\mathfrak p_1$。

**(c)** 若 $sx=0$ 且 $s\in S$，则 $x$ 不能在 $S$ 中，故 $x\in A$。集合 $\mathfrak n$ 是理想（两个见证相乘可同时湮灭，任意 $R$-倍仍被同一见证湮灭）。因此它是 $R$ 中包含于 $A$ 的理想，必包含于 $\mathfrak p_0$，也为 $A$ 的理想。

**(d)** 若 $x\in S$，任意首一多项式在 $x$ 的值仍属于 $S$：用 Horner 形式，从 $x+a$ 开始，交替乘 $x$ 和加上 $A$ 中系数，每步均保留在 $S$ 中。因此该值不可能为零，所以所有在 $A$ 上整的 $R$ 元素都在 $A$。

**(e)** 当 $R$ 是域，非零 $x,x^{-1}$ 不可能都在 $S$（积为 $1$），故 $A$ 是 $R$ 的赋值环。$\mathfrak p_0$ 是 $R$ 的真理想，故零。$A$ 的单位不能乘 $S$ 元素到 $A$，而任一非零非单位 $a\in A$ 有 $a^{-1}\in S$，该逆元给出 $\mathfrak p_1$ 的见证。连同 $0\in\mathfrak p_1$，得到 $\mathfrak p_1=\mathfrak m(A)$。

---
