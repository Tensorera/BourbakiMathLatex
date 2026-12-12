## 题面

**第 7 题** ¶

设 R 为环。若有序对 (A, p) 由 R 的子环 A 及 A 的素理想 p 组成，且不存在由 R 的子环 A' 及 A' 的素理想 p' 组成的有序对满足 A ⊂ A'、A' ≠ A 且 p' ∩ A = p，则称 (A, p) 在 R 中是极大的。

**(a)** 对于 R 的每个子环 B 及 B 的每个素理想 q，存在在 R 中极大的有序对 $(A, p)$，使 $A \supset B$ 且 $q = p \cap B$。

**(b)** 有序对 (A, p) 在 R 中极大的充要条件是：对于所有 $s \in R - A$，存在元素 $c_{i} \in p$ 的有限族（$1 \leqslant i \leqslant n$），使元素 $b = c_{1}s + c_{2}s^{2} + \cdots + c_{n}s^{n}$ 属于 A - p（使用《代数》第二章 § 2 第 5 节命题 11 的推论 3）。

**(c)** 证明若有序对 $(\mathbf{A},\mathfrak{p})$ 在 $\mathbf{R}$ 中极大，则 $\mathbf{R} - \mathbf{A}$ 中两个元素之积属于 $\mathbf{R} - \mathbf{A}$。（若 $s,s'$ 属于 $\mathbf{R} - \mathbf{A}$ 且 $ss' = a\in \mathbf{A}$，考虑满足下述条件的最小整数 $n,m$：存在 $c_{i}\in \mathfrak{p}$（$1\leqslant i\leqslant n$）使 $b = \sum_{i}c_{i}s^{i}\in \mathbf{A} - \mathfrak{p}$，以及 $c_{j}'\in \mathfrak{p}$（$1\leqslant j\leqslant m$）使

$$
b ^ {\prime} = \sum_ {j} c _ {j} ^ {\prime} s ^ {\prime j} \in A - p;
$$

例如设 $n \geqslant m$，考察 $bb' \in A - p$，由整数 $n$ 的定义得到矛盾。）

**(d)** 在 (c) 的假设下，令 $S = R - A$；证明理想 $p_1$ 是 $A$ 中由 $a \in A$ 构成的集合，其中存在 $s \in S$ 使 $sa \in A$，并且它包含于 $p$（使用 (b)）。同理，理想 $p_0$ 是 $A$ 中由 $a \in A$ 构成的集合，其中 $sa \in A$ 对所有 $s \in S$ 成立，并且它包含于 $p$（习题 6 (b)）。记 $A' = A / p_0$、$p' = p / p_0$ 和 $R' = R / p_0$；有序对 $(A', p')$ 于是是整环 $\mathbf{R}'$ 中的极大有序对，并且对于每个非零 $a' \in \mathbf{A}'$，存在 $s' \in \mathbf{S}' = \mathbf{R}' - \mathbf{A}'$，使 $s'a' \in \mathbf{S}'$。

**(e)** 设 $(\mathbf{A},\mathfrak{p})$ 为整域 $\mathbf{R}$ 中的极大有序对，使得对于每个非零 $a\in \mathbf{A}$，存在 $s\in S = R - A$ 使 $sa\in S$。记 $\mathrm{S}_0 = \mathrm{S}\cup \{1\}$，并令 $\mathbb{R}_0$ 表示分式环 $\mathrm{S}_0^{-1}\mathrm{R}$；典范同态 $\mathbb{R}\to \mathbb{R}_0$ 是单射，因而将 $\mathbb{R}$ 识别为 $\mathbb{R}_0$ 的子环。证明 $\mathbb{R}_0$ 是域，并可识别为 $\mathbb{R}$ 的分式域。令 $(\mathbf{B},\mathfrak{q})$ 为 $\mathbb{R}_0$ 中的极大有序对，使 $\mathbf{B}\supset \mathbf{A}$ 且 $\mathfrak{q}\cap \mathbf{A} = \mathfrak{p}$。证明 $\mathbf{B}\cap \mathbf{R} = \mathbf{A}$；换言之，$\mathbf{A}$ 是 $\mathbf{R}$ 与 $\mathbb{R}_0$ 中某个赋值环的交，且 $\mathfrak{p}$ 是 $\mathbf{A}$ 与该赋值环的极大理想的交。

**(f)**

## 解答

**(a)** 对延拓对按子环包含且素理想相应收缩排序。链的子环之并为子环，链中的素理想之并在其中为素（检验有限个元素可升到同一项），并保持与初始 $B$ 的收缩。由 Zorn 引理有极大对。

**(b)** 存在 $A[s]$ 的素理想收缩为 $\mathfrak p$，当且仅当 $\mathfrak p A[s]$ 避开 $A\setminus\mathfrak p$（局部化后选极大理想）。所以极大性恰要求对每个 $s\notin A$，有 $\mathfrak p A[s]\cap(A\setminus\mathfrak p)\ne\varnothing$；因为任一严格延拓都会包含某个这样的 $s$，可收缩到 $A[s]$。将交中的元素写成以 $\mathfrak p$ 中元素为系数的关于 $s$ 的多项式，再减去属于 $\mathfrak p$ 的常数项，得到所述 $b$，反向也显然。

**(c)** 若 $ss'=a\in A$，取题给的最小 $n,m$，交换两者可设 $n\ge m$。由 $b'=\sum_{j=1}^m c'_j s'^j$ 得
$$
b's^m=\sum_{j=1}^m c'_j a^j s^{m-j}.
$$
所以在 $bb'=\sum_i c_i b' s^i$ 中，每项 $i\ge m$ 可用此式代换，成为次数至多 $i-1$、系数在 $\mathfrak p$ 中的多项式项；$i<m$ 的项也有次数小于 $n$ 且系数在 $\mathfrak p$ 中，因为 $b'\in A$。而 $bb'\in A\setminus\mathfrak p$。再去掉常数项，得到 (b) 的次数小于 $n$ 的见证，矛盾。

**(d)** 在非平凡情形 $A\ne R$，由第 6 题得到 $\mathfrak p_0,\mathfrak p_1$。若 $a\in\mathfrak p_1\setminus\mathfrak p$，取 $s\notin A$ 使 $sa\in A$。对 $s$ 用 (b) 得 $b=\sum_i c_i s^i\in A\setminus\mathfrak p$，则 $a^n b=\sum_i c_i a^{n-i}(as)^i\in\mathfrak p$，与素性矛盾，故 $\mathfrak p_1\subseteq\mathfrak p$，继而 $\mathfrak p_0\subseteq\mathfrak p$。$R/\mathfrak p_0$ 为整环，且任何商中的严格延拓都拉回为原对的严格延拓，所以商对极大。若 $a'$ 非零，以 $a\notin\mathfrak p_0$ 表示，则存在 $s\in S$ 使 $sa\in S$；两者的类仍在 $S'$ 中，因为 $\mathfrak p_0\subset A$。当 $A=R$ 时 $(c)$ 空真，但 $\mathfrak p_0$ 的该定义给 $R$，故 $(d)$ 的整环商结论须限于 $A\ne R$。

**(e)** $S_0$ 乘性且不含零。$R_0$ 中不仅 $s\in S$ 可逆，对非零 $a\in A$，取 $s$ 使 $sa\in S$，则 $s/(sa)$ 是 $a$ 的逆。故 $R_0=\operatorname{Frac}R$。取题中的极大对 $(B,\mathfrak q)$，则 $(B\cap R,\mathfrak q\cap R)$ 延拓原对，极大性迫使 $B\cap R=A$。由 (c) 与第 6 题 (e)，$B$ 是域 $R_0$ 的赋值环（若 $B=R_0$，同样成立）。由 (d) 对 $B\ne R_0$ 给 $\mathfrak m(B)=\mathfrak p_1(B)\subseteq\mathfrak q$，故 $\mathfrak q=\mathfrak m(B)$；若 $B=R_0$，其素理想也就是极大理想零。因而 $\mathfrak p$ 是题所求的收缩。

**(f)** 本文件的小问正文缺失。按英文原书第 VI.443 页，令 $K_0$ 为域、$A_0=K_0[X]$、$B=A_0[[Y]]$、$R=B[1/Y]$，并令 $\mathfrak p=YB$、$A=K_0+\mathfrak p$。需给出使 $A=C\cap R,\ \mathfrak p=\mathfrak m(C)\cap A$ 的赋值环 $C$，并证明 $\operatorname{Frac}A=\operatorname{Frac}R$、每个非零 $a\in A$ 为两个 $R\setminus A$ 元素之商，但 $(A,\mathfrak p)$ 不极大。

将 $\operatorname{Frac}R$ 嵌入 $K_0(X)((Y))$。对非零级数取 $(Y\text{ 的最低指数},-\deg_X\text{其首系数})$，第二坐标用 $K_0(X)$ 的无穷远赋值，整体按字典序。这是赋值：乘法时两个首指数与首系数分别相加其值，加法若最低指数相等，则由首系数赋值不等式或首项抵消给出估值不等式。令 $C$ 为非负值环。在 $R$ 中，正 $Y$-阶的元素全部在 $C$；零 $Y$-阶时首系数属于 $K_0[X]$，其无穷远值非负恰表示它是非零常数。负 $Y$-阶则不在 $C$。故 $C\cap R=A$，严格正值与 $A$ 的交恰为 $YB$。因 $YB\subset A$ 且 $Y\in A$，$B\subset\operatorname{Frac}A$，故两分式域相同。对非零 $a\in A$，取 $k$ 大于它的 $Y$-阶，$s=Y^{-k}$ 及 $s'=sa$ 都有负阶，属于 $R\setminus A$，且 $a=s'/s$。然而 $A\subsetneq B$（$X$ 不在 $A$ 中），而 $\mathfrak p=YB$ 是 $B$ 的素理想，其收缩就是原 $\mathfrak p$，所以原对不极大。

---
