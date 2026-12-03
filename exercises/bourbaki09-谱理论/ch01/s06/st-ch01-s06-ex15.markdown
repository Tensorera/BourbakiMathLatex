## 题面

**a)** 设 A 为交换星代数。若 x 与 y 是 A 中满足 $x \leqslant y$ 的正元素，则 $x^{2} \leqslant y^{2}$。

**b)** 存在一个星代数 A 及 A 中元素 x、y，使得 $0 \leqslant x \leqslant y$，但 $x^{2}$ 并不成立$\leqslant y^{2}$。

**c)** 存在一个星代数 A 及 A 中元素 $x$ 与 $y$，使得 $|x + y|$ 并不小于等于 $\leqslant |x| + |y|$。

## 解答

**a)** 交换性使 $(y-x)(y+x)=y^2-x^2$ 为两个可交换正元的积，仍为正元（也可在交换 Gelfand 表示中逐点比较），故成立。

**b)** 在 $M_2(\mathbb C)$ 中取
$$
x=\begin{pmatrix}1&0\\0&0\end{pmatrix},\qquad
y=x+\begin{pmatrix}1&1\\1&1\end{pmatrix}
=\begin{pmatrix}2&1\\1&1\end{pmatrix}.
$$
显然 $0\le x\le y$，但 $y^2-x^2=\begin{pmatrix}4&3\\3&2\end{pmatrix}$ 的行列式为 $-1$，故非正。

**c)** 取 $x=E_{11}$、$y=E_{12}$。则 $|x|+|y|=E_{11}+E_{22}=1$，而 $(x+y)^*(x+y)$ 是全为 $1$ 的二阶矩阵，具有特征值 $2,0$。因此 $|x+y|$ 具有特征值 $\sqrt2>1$，故不小于等于 $1$。

---
