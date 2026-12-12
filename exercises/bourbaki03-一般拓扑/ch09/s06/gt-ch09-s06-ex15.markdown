## 题面

\* 设 $\mu$ 是 $\mathbf{R}$ 上的勒贝格测度；定义容度 $f$（$\mathbf{R}^2$ 上的，满足习题 12 中条件 (AL)）：令 $f(\mathbf{A}) = \mu^{*}(\mathrm{pr}_{1}\mathbf{A})$（命题 15）。

a) 设 A 是 $R^{2}$ 的不可容有界子集（习题 14），$B_{0}$ 是圆周 $\|x\| = r$，使 A 包含于开圆盘 $\|x\| < r$ 中，并设 $B_{1}$ 是圆周 $\|x\| = r'$，其半径 $r' > r$。试证 $A \cup B_{0}$ 与 $A \cup B_{1}$ 都是可容的，尽管其交 A 不是。

b) 对每个 $n$，用 $\mathbf{C}_n$ 表示由所有满足下式的 $x \in \mathbb{R}^2$ 组成的集：

$$
r <   | | \boldsymbol {x} | | <   r + \frac {\mathrm{I}}{n}.
$$

试证 $\mathbf{A} \cup \mathbf{C}_n$ 的每一个都是可容的，尽管它们的交不是，且有 $\inf_n f(\mathbf{C}_n) \neq f\left(\bigcap_n \mathbf{C}_n\right)$。 *

## 解答

在紧集 $K,K'$ 上，投影是紧的可测集，且
\[
\operatorname{pr}_1(K\cup K')=\operatorname{pr}_1 K\cup\operatorname{pr}_1 K',\qquad
\operatorname{pr}_1(K\cap K')\subset\operatorname{pr}_1 K\cap\operatorname{pr}_1 K',
\]
故测度的并交加法式给出 (AL)。整体是容量由第 9 目命题 15。且此处 $f=f^*$：开集 $U\subset\mathbb R^2$ 是紧集的递增并，所以 $f_*(U)=f(U)$。对任意 $A$，将其第一投影以开集 $O\subset\mathbb R$ 从外逼近，再用开邻域 $O\times\mathbb R$，给出 $f^*(A)\le f(A)$；反向由单调性。

**a)** 圆周 $B_0,B_1$ 的第一投影分别为 $[-r,r],[-r',r']$，各已包含 $A$ 的第一投影。因此 $f(A\cup B_i)=f(B_i)$，而 $B_i$ 是其中的紧子集，故 $A\cup B_i$ 可容。两圆周互不交、都和 $A$ 不交，两个并集的交恰为不可容的 $A$。

**b)** $C_n$ 的第一投影为 $(-r-1/n,r+1/n)$，已包含 $A$ 的第一投影，故 $f(A\cup C_n)=2(r+1/n)$。每个半径 $s\in]r,r+1/n[$ 的圆周都在 $C_n$ 中，是容量 $2s$ 的紧集。取 $s\uparrow r+1/n$ 得 $A\cup C_n$ 可容。$\bigcap_n C_n=\varnothing$，所以 $\bigcap_n(A\cup C_n)=A$ 仍不可容，且 $\inf_n f(C_n)=2r>0=f(\varnothing)$。

---
