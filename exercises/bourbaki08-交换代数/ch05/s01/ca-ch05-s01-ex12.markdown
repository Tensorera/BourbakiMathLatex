## 题面

**第 12 题** ¶ \*

设 A 为复变量的（取复值的）整函数环。它是一个整环，其分式域是复变量的亚纯函数域。

**(a)** 证明 $\mathbf{A}$ 是完全整闭的。

**(b)** 对所有 $x \in \mathbf{A}$，设 $Z(x)$ 为 $x$ 的零点集（它是 $\mathbf{C}$ 的闭子集，当 $x \neq 0$ 时是离散的（从而可数））。若 $\mathfrak{a}$ 是 $\mathbf{A}$ 的一个异于 $\mathbf{A}$ 与 (0) 的理想，证明诸 $Z(x)$（对 $x \in \mathfrak{a}$）构成一个滤子基 $\mathfrak{F}_{\mathfrak{a}}$。（若 $x$ 与 $y$ 是两个没有公共零点的整函数，试利用 Mittag-Leffler 定理证明可以写出 $1 / xy = u / x + v / y$，其中 $u$ 与 $v$ 属于 $\mathbf{A}$，并由此推出 $Ax + Ay = A$。）反之，对每个滤子 $\mathfrak{F}$（在 $\mathbf{C}$ 上、且 $\mathbf{C}$ 的某个闭离散子集属于它），集合 $\mathfrak{a}(\mathfrak{F})$（由 $x \in \mathbf{A}$ 中使 $Z(x) \in \mathfrak{F}$ 者组成）是 $\mathbf{A}$ 的一个理想。证明：$\mathfrak{F}_{\mathfrak{a}(\mathfrak{F})} = \mathfrak{F}$ 对每个滤子 $\mathfrak{F}$（$\mathbf{C}$ 的某个闭离散子集属于它）成立，且有 $\mathfrak{a}(\mathfrak{F}) \supset \mathfrak{a}$ 对每个理想 $\mathfrak{a}$（$\mathbf{A}$ 的、异于 $\mathbf{A}$ 与 (0) 的）成立。

**(c)** 若 $\mathfrak{p} \neq (0)$ 是 $\mathbf{A}$ 的素理想，证明 $\mathfrak{F}_{\mathfrak{p}}$ 是超滤子。（限于 $\mathfrak{F}_{\mathfrak{p}}$ 中所有集合都是无穷集的情形，证明：若 $\mathbf{M} \in \mathfrak{F}_{\mathfrak{p}}$ 是两个无公共点的无穷集 $\mathbf{M}'$、$\mathbf{M}''$ 之并，则其中之一属于 $\mathfrak{F}_{\mathfrak{p}}$。）反之，对每个超滤子 $\mathfrak{U}$（在 $\mathbf{C}$ 上、且 $\mathbf{C}$ 的某个闭离散子集属于它），$\mathfrak{a}(\mathfrak{U})$ 是 $\mathbf{A}$ 的一个极大理想；试得出其逆。

**(d)** 设 $\mathfrak{U}$ 为 $\mathbf{C}$ 上的一个超滤子，它是在典范单射 $\mathbf{Z} \to \mathbf{C}$ 下、一个 $\mathbf{Z}$ 上的非平凡超滤子的像。证明存在非极大的素理想 $\mathfrak{p}$（$\mathbf{A}$ 的）使 $\mathfrak{F}_{\mathfrak{p}} = \mathfrak{U}$。（对所有 $x \in \mathfrak{a}(\mathfrak{U})$ 及所有 $n \in \mathbf{Z}$，设 $\omega_x(n)$ 为 $x$ 在点 $n$ 处的阶（$\omega_x(n) = 0$，若 $x(n) \neq 0$）；考虑集合 $\mathfrak{p}$：它由诸 $x \in \mathfrak{a}(\mathfrak{U})$（使 $\lim_{\mathfrak{u}} \omega_x = +\infty$ 者）组成。）

**(e)** 用 (d) 的记号，设 m 为极大理想 $\mathfrak{a}(\mathfrak{U})$。证明整环 $A_{m}$ 不是完全整闭的（考虑亚纯函数 $1/(\sin\pi z)$）。

## 解答

**(a)** 若亚纯函数 $f$ 满足对某个非零整函数 $d$，$df^n$ 对所有 $n\ge0$ 都是整函数，那么在任意一点 $z$ 有 $\operatorname{ord}_z(d)+n\operatorname{ord}_z(f)\ge0$。令 $n$ 充分大即知 $f$ 无极点，所以 $f\in A$。

**(b)** 先证 Bézout 性质。若 $x,y$ 无共同零点，可用 Mittag-Leffler 定理选取亚纯函数 $F$，使其在 $x$ 的零点处具有 $1/(xy)$ 的主部，且无其他极点。于是 $u=xF$、$v=y(1/(xy)-F)$ 为整函数，满足 $uy+vx=1$。对一般非零 $x,y$，用 Weierstrass 定理构造整函数 $d$，使其在每点的零阶为二者零阶的最小值。$x/d,y/d$ 无共同零点，故 $d\in Ax+Ay$，且 $Z(d)=Z(x)\cap Z(y)$。若其中一个函数为零，交集论断直接成立。

真理想中没有处处非零的整函数，故其零点集族不含空集，并由上述交集性质形成滤子基。以下 $\mathfrak F_{\mathfrak a}$ 记该基生成的滤子。反之，给定这类滤子 $\mathfrak F$，由 $Z(fg)\supseteq Z(f)$ 和 $Z(f+g)\supseteq Z(f)\cap Z(g)$，$\mathfrak a(\mathfrak F)$ 为理想。取闭离散的 $D\in\mathfrak F$。对每个 $E\in\mathfrak F$，$E\cap D$ 仍属于滤子，而且是闭离散集，故可由整函数精确实现为零点集。这说明 $\mathfrak F_{\mathfrak a(\mathfrak F)}=\mathfrak F$。最后，$\mathfrak a$ 的每个元素的零点集都在 $\mathfrak F_{\mathfrak a}$ 内，故 $\mathfrak a\subseteq \mathfrak a(\mathfrak F_{\mathfrak a})$。

**(c)** 取 $0\ne f\in\mathfrak p$。任意集合 $E\subset\mathbb C$ 将 $Z(f)$ 分成两个闭离散部分。按 $f$ 原有的零点重数，用 Weierstrass 定理把其中一部分分配给 $g$，令 $h=f/g$，则 $h$ 的零点恰为另一部分。由于 $gh=f\in\mathfrak p$，至少有一个因子在 $\mathfrak p$，故 $E$ 或其补集属于 $\mathfrak F_{\mathfrak p}$。这证明超滤性质。反之，若 $f\notin\mathfrak a(\mathfrak U)$，取 $D\in\mathfrak U$ 闭离散，使 $D\setminus Z(f)\in\mathfrak U$，并选取零点集恰为 $D\setminus Z(f)$ 的整函数 $h$。$h\in\mathfrak a(\mathfrak U)$，且 $f,h$ 无共同零点，由 (b) 生成单位理想，所以 $\mathfrak a(\mathfrak U)$ 极大。若 $\mathfrak m$ 是极大理想，它非零（$A$ 不是域），由 (b) 及刚证的结论得 $\mathfrak m=\mathfrak a(\mathfrak F_{\mathfrak m})$，即为所需逆命题。

**(d)** 用 $\mathfrak u$ 记 $\mathbb Z$ 上给定的非主超滤子，且置 $\operatorname{ord}_n(0)=+\infty$。令 $\mathfrak p$ 由满足
$$
\{n\in\mathbb Z:\operatorname{ord}_n(f)>M\}\in\mathfrak u\quad\text{对每个 }M\ge0
$$
的 $f$ 组成。零阶对积相加、对和至少为两者之小，因此它是理想。若两个函数都不在 $\mathfrak p$，它们的零阶各在某个超滤子成员上有一个有限上界，故它们的积也满足此有界性质。这证明 $\mathfrak p$ 素。用 Weierstrass 定理取非零整函数 $d$，在每个整数 $n$ 有重数 $|n|+1$ 的零点，且无其他零点。因 $\mathfrak u$ 包含余有限集，$d\in\mathfrak p$；而 $\sin\pi z\in\mathfrak a(\mathfrak U)\setminus\mathfrak p$，所以 $\mathfrak p$ 非极大。同样，对任意 $E\in\mathfrak U$，在 $E\cap\mathbb Z$ 上按重数 $|n|+1$ 指定零点得到 $\mathfrak p$ 中的元素，且它的零点集包含于 $E$。反过来 $\mathfrak p\subset\mathfrak a(\mathfrak U)$，故 $\mathfrak F_{\mathfrak p}=\mathfrak U$。

**(e)** 令 $s=\sin\pi z$，$d$ 仍取 (d) 中所构造的函数。$s\in\mathfrak m$，故 $1/s\notin A_{\mathfrak m}$。但每个 $d/s^k$ 的极点只能位于有限个满足 $|n|+1<k$ 的整数。用一个仅在这些点消去极点的非零多项式作分母，该多项式的零点集有限，因而不属于 $\mathfrak m$。于是 $d/s^k\in A_{\mathfrak m}$ 对所有 $k$ 成立，证明 $1/s$ 几乎整而不在局部化中。

---
