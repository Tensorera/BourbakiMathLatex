## 题面

**第 6 题**

设 $k$ 为域，$\mathbf{B}$ 为多项式环 $k[\mathbf{X},\mathbf{Y}]$，$\mathbf{A}$ 为子模 $k[\mathbf{X}^2,\mathbf{XY},\mathbf{Y}^2]$（包含于 $\mathbf{B}$）。

**(a)** 证明 A 是整闭 Noether 整环，且 B 是有限生成 A-模。

**(b)** 证明 A 的理想 $p = AX^{2} + AXY$ 是高度为 1 的素理想（从而是除性的），但 B-模 $p \otimes_{A} B$ 是非零 $\neq 0$ 的扭模，从而不是自反的；B 的理想 pB 不是除性的，典范映射 $p \otimes_{A} B \to pB$ 不是单射，且 p 不是平坦 A-模。

## 解答

**(a)** $A$ 由三个元素生成，是 Noether 环。按单项式总次数奇偶分解，$A$ 是 $B$ 的偶次数部分，且 $B=A+AX+AY$，故 $B$ 在 $A$ 上有限。若 $f\in B\cap\operatorname{Frac}(A)$，则可找非零偶多项式 $a$ 使 $af$ 为偶多项式。取奇部分后可知 $f$ 也为偶多项式。因此 $A=B\cap\operatorname{Frac}(A)$，由 $B$ 正规即得 $A$ 正规。

**(b)** $\mathfrak p=(X^2,XY)A$ 是将 $X$ 置零的核，商为 $k[Y^2]$，故是高度一素理想，因而除性。将 $\mathfrak p$ 表为由 $X^2,XY$ 生成的模。一个关系 $(a,b)$ 在 $B$ 中满足 $aX+bY=0$，故为 $h(Y,-X)$。因为 $a,b$ 都为偶多项式，$h$ 为奇多项式，而奇部分是 $AX+AY$。所以在 $A$ 上关系由 $(XY,-X^2)$ 和 $(Y^2,-XY)$ 生成。扩张标量得到
$$
\mathfrak p\otimes_A B=B^2/\big((X,Y)(Y,-X)\big).
$$
乘法映射到 $\mathfrak pB=X(X,Y)$ 的核为 $B(Y,-X)/(X,Y)(Y,-X)\simeq B/(X,Y)$，因而为非零挠子模。这也说明题面中的“是挠模”须理解为“有非零挠子模”：整个张量模有秩一，因为其像 $\mathfrak pB$ 有秩一。它不是自反模，$\mathfrak pB$ 的除性闭包为 $XB$（两个生成元最大公因子为 $X$），故 $\mathfrak pB$ 不除性。若 $\mathfrak p$ 平坦，则有限呈示性使它为有限生成投射模，扩张到 $B$ 后仍投射，不能有非零挠子模，矛盾。

---
