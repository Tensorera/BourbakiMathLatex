## 题面

设 A 是向量空间 E 中的一个凸集，x 是 A 的一点。我们把由 x 以及 A 中这样的 $y \neq x$ （过 x 与 y 的直线包含一个开线段，它含于 A 且含 x）所构成的集合称为 x 在 A 中的刻面。A 的（关于由 A 生成的线性流形的）代数内点（相应地，极点）（II, 第 26 页）是指在 A 中的刻面等于 A（相应地，缩为一点）的那些点。

**a)** 证明：刻面 $\mathrm{F}_x$ （一点 $x \in \mathbf{A}$ 的刻面）是最大的凸集 $\mathbf{B} \subset \mathbf{A}$ ，使得 $x$ 是 $\mathbf{B}$ （关于由 $\mathbf{B}$ 生成的线性流形）的代数内点。

**b)** 对每一点 $y \in \mathbf{F}_x$ ，刻面 $\mathbf{F}_y$ （$y$ 在 $\mathbf{A}$ 中的刻面）与 $y$ 在 $\mathbf{F}_x$ 中的刻面恒同。要使 $\mathbf{F}_y = \mathbf{F}_x$ ，必须且只需 $y$ 是 $\mathbf{F}_x$ （关于由 $\mathbf{F}_x$ 生成的线性流形）的代数内点。由此推出：如果 $\mathbf{F}_x$ 是有限维的，且 $y$ 是 $\mathbf{F}_x$ （关于由 $\mathbf{F}_x$ 生成的线性流形）的非代数内点，那么 $\mathbf{F}_y$ 的维数严格小于 $\mathbf{F}_x$ 的维数。

**c)** E 中与 A 相交且满足下述条件的线性流形 V 称为 A 的支撑流形：对每个 $x \in A \cap V$ ，每个含于 A 且含 x 的开线段必然含于 V。证明：对所有 $x \in A$ ，由 x 在 A 中的刻面 $F_{x}$ 生成的线性流形 M 是包含 x 的最小支撑流形，且 $M \cap A = F_{x}$ 。对 A 的每个支撑流形 V，交 $V \cap A$ 是它的每个代数内点（关于由 $V \cap A$ 生成的线性流形）在 A 中的刻面。

$d$ ) 设 $\mathbf{A}$ 与 $\mathbf{B}$ 是 $\mathbf{E}$ 中两个凸集。对每一点 $x\in \mathbf{A}\cap \mathbf{B}$ ，$x$ 在 $\mathbf{A}\cap \mathbf{B}$ 中的刻面是 $x$ 在 $\mathbf{A}$ 中与在 $\mathbf{B}$ 中诸刻面之交。

**e)** 设 B 是 Hausdorff 拓扑向量空间 E 中的一个闭凸集，且 B 含有一个具有有限余维数 n 的闭线性流形 M；那么 B 的每一点在 B 中的刻面都含有一个余维数为 n 的闭线性流形（II, 第 67 页, 习题 14, d)）。如果 A 是一个凸集，那么 A ∩ B 的一点 x 在 A ∩ B 中的刻面是有限维的，当且仅当 x 在 A 中的刻面是有限维的：进而，若 p 与 q 分别是 x 在 A 中的刻面与 x 在 A ∩ B 中的刻面的维数，则 $p \leqslant q + n$ 。特别地，如果 $x \in A \cap B$ 是 A ∩ B 的一个极点，那么它在 A 中的刻面的维数 $\leqslant n$ 。

**f)** 由 e) 推出：如果 A 是紧的，且 V 是 E 中一个具有有限余维数 n 的闭线性流形，那么 $V \cap A$ 的每个极点至多是 A 的 $n + 1$ 个极点的线性组合。

## 解答

将题中的点 $x$ 固定。对 $y\in A$，有 $y\in F_x$ 当且仅当存在 $\varepsilon>0$ 使 $x-\varepsilon(y-x)\in A$。等价地，$x$ 是 $y$ 与 $A$ 中另一点的严格凸组合。以下把具有「一条线段的相对内部与之相交时，两个端点也在其中」性质的凸子集称为面。

**a)** 若 $y_1,y_2\in F_x$，取共同的 $\varepsilon>0$，使 $x-\varepsilon(y_i-x)\in A$ 对 $i=1,2$ 成立。取凸组合即知 $F_x$ 凸。对 $y\in F_x$，反向点 $z=x-\varepsilon(y-x)$ 也在 $F_x$，因为可用 $y$ 将 $x$ 表为严格凸组合。因而 $x$ 是 $F_x$ 的相对代数内点。更明确地，$F_x-x$ 包含其张成空间内每条过零直线的一个零点邻域，因为它凸且吸收每个生成方向的正负倍数。任何包含 $x$ 为相对代数内点的凸子集 $B\subset A$ 都满足上述反向点条件，故 $B\subset F_x$。

**b)** $F_x$ 是 $A$ 的面。事实上若 $y\in F_x$ 是 $u,v\in A$ 的严格凸组合，把此组合代入 $x=\theta y+(1-\theta)z$，即将 $x$ 分别写成 $u$ 或 $v$ 与 $A$ 中另一点的严格凸组合。所以 $u,v\in F_x$。于是穿过 $y\in F_x$ 的 $A$ 中开线段全在 $F_x$，且 $F_y$ 在 $A$ 和在 $F_x$ 中的定义给出相同集合。$F_y=F_x$ 恰好是相对代数内点的条件。有限维情形，一个与 $F_x$ 同维的凸子集有相对于 $\operatorname{aff}F_x$ 的非空内部，若该子集还是面，则它含 $F_x$ 的相对内点，故等于 $F_x$。由此得维数严格下降。

**c)** 令 $M=\operatorname{aff}F_x$。若 $y\in A\cap M$，由 a) 的相对代数内点性质，可在 $F_x$ 中沿 $y-x$ 的反向稍移，故 $y\in F_x$，即 $A\cap M=F_x$。由 b) 的面性质，$M$ 是支撑流形。任一含 $x$ 的支撑流形必须包含每条穿过 $x$ 的开线段，从而包含 $F_x$ 的所有方向，并包含 $M$。若 $V$ 为支撑流形且 $y$ 是 $A\cap V$ 的相对代数内点，反向点条件给出 $A\cap V\subset F_y$，且支撑流形性质给出 $F_y\subset A\cap V$。

**d)** $y\in F_x(A)\cap F_x(B)$ 时，可用同一个较小的反向步长，使反向点同时属于 $A$ 和 $B$。反向包含由定义即得。

**e)** 写 $M=m+L$。对 $b\in B$ 与 $v\in L$，$(1-t)b+t(m+v/t)\in B$ 当 $0<t\le1$，令 $t\downarrow0$ 得 $b+v\in B$。故 $x+L$ 全在 $B$ 中，并由反向点条件包含在 $F_x(B)$。令 $D=\operatorname{span}(F_x(A)-x)$。由于 $x$ 是 $F_x(A)$ 的相对代数内点，$F_x(A)\cap(x+L)$ 的仿射维数是 $\dim(D\cap L)$。由 d)，它包含在 $F_x(A\cap B)$ 内，故 $q\ge\dim(D\cap L)$，而 $D/(D\cap L)$ 嵌入 $E/L$，维数至多 $n$。这证明有限维的等价及 $q\le p\le q+n$。若 $x$ 为极点，则 $q=0$。

**f)** 对 $B=V$ 应用 e)，得到 $F_x(A)$ 的维数 $p\le n$。它由 c) 写成 $A$ 与过 $x$ 的有限维仿射子空间的交，故为紧凸集。有限维的 Minkowski 定理与 Carathéodory 定理把 $x$ 写成 $F_x(A)$ 至多 $p+1$ 个极点的凸组合。也可逐次选过相对内点的直线，将其写成边界两点的凸组合，再对支撑面归纳，最后用仿射相关关系删去多余点。由 b) 的面性质，$F_x(A)$ 的极点也是 $A$ 的极点。

---
