## 题面

**第 5 题** ¶

设 k 为域，K = k(X, Y) 是 k 上两个不定元的有理函数域。记 $x_{1} = X$、$y_{1} = Y$，并对 $n \geqslant 1$ 归纳定义 K 中的元素 $x_{n+1} = y_{n}$ 和 $y_{n+1} = x_{n}y_{n}^{-1}$。

**(a)** 写 $\mathbf{A}_n = k[x_n, y_n]$；序列 $(\mathbf{A}_n)$ 递增，并且若

$$
\mathfrak {m} _ {n} = \mathrm{A} _ {n} x _ {n} + \mathrm{A} _ {n} y _ {n},
$$

$m_{n}$ 是 $A_{n}$ 的极大理想，且 $m_{n} = A_{n} \cap m_{n+1}$；在环 $A = \bigcap_{n} A_{n}$ 中，$m = \bigcap_{n} m_{n}$ 是极大理想。

**(b)** 设 $v$ 为 $\mathbf{K}$ 上由 $v(\mathbf{X}) = \rho = (1 + \sqrt{5}) / 2$、$v(\mathbf{Y}) = 1$ 定义的赋值；令 $\mathbf{B}$ 和 $\mathfrak{p}$ 为 $v$ 的环和理想；证明 $\mathfrak{m} = \mathfrak{p} \cap \mathbf{A}$（注意 $\rho^2 - \rho - 1 = 0$，并用此计算 $v(y_n)$）。证明对于单项式 $\mathbf{X}^i\mathbf{Y}^j$（$i, j$ 为正整数或负整数）属于 $\mathbf{A}$ 的充要条件是 $i\left(\frac{1 + \sqrt{5}}{2}\right) + j > 0$；因此，对于每个单项式 $z = \mathbf{X}^i\mathbf{Y}^j$，要么 $z \in \mathbf{A}$，要么 $1/z \in \mathbf{A}$。

**(c)** 证明 $B = A_{m}$（将 $t \in B$ 写成 X、Y 中两个多项式之商的形式，并证明在这两个多项式中，v 取最小值的单项式……）。

**(d)** 证明对所有 $n$，$(\mathbf{A}_{n+1})_{\mathfrak{m}_{n+1}}$ 是 $(\mathbf{A}_n)_{\mathfrak{m}_n}$ 在 $v$ 方向上的素二次变换（练习 4）。

## 解答

**(a)** 题面两个交号应为有向并号。因为 $x_n=x_{n+1}y_{n+1}$、$y_n=x_{n+1}$，所以 $A_n\subseteq A_{n+1}$。每一对 $(x_n,y_n)$ 都生成同一有理函数域，故代数独立，$A_n$ 为二元多项式环。新坐标的零点映到旧坐标零点，故相应求值核 $\mathfrak m_n$ 极大且为 $\mathfrak m_{n+1}$ 的收缩。相容求值在 $A=\bigcup_n A_n$ 上给满射到 $k$，核 $\mathfrak m=\bigcup_n\mathfrak m_n$ 极大。

**(b)** 设 $\rho=(1+\sqrt5)/2$。递推给 $v(x_n)=\rho v(y_n)$、$v(y_{n+1})=(\rho-1)v(y_n)=\rho^{-1}v(y_n)$，故两值均严格正。在每个 $A_n$ 上，正次单项式值正，常数项非零时总值为零。因此 $\mathfrak p\cap A=\mathfrak m$。若单项式 $z=X^iY^j$ 非常数，在 $A$ 中必有正值（它只可能以一次幂指数为零的常数项取得值零，而 $i\rho+j=0$ 仅在 $i=j=0$）。反之，在从 $(x_n,y_n)$ 到 $(x_{n+1},y_{n+1})$ 的指数变换下，$(a,b)$ 变为 $(a+b,a)$。此对称矩阵的特征值为 $\rho,-\rho^{-1}$，$\rho$ 的特征向量 $(\rho,1)$ 两坐标均正。若 $i\rho+j>0$，初始向量在该特征向量上的系数为正，反复变换后两个坐标都正（另一特征分量趋零）。故 $z$ 属于某个 $A_n$。因此正值或其倒数正值两者有一，常数 $1$ 本身也属于 $A$。

**(c)** $A_\mathfrak m\subseteq B$ 已由 $\mathfrak p\cap A=\mathfrak m$。反之将 $t\in B$ 写成 $P/Q$，其中 $P,Q$ 为 $X,Y$ 的非零多项式；$t=0$ 平凡。因 $\rho$ 无理，每个多项式内部不同单项式值不同，故分别有唯一最小值单项式 $M_P,M_Q$。归一化 $P/M_P,Q/M_Q$，它们是非零常数加上正值 Laurent 单项式的和；由 (b) 属于 $A\setminus\mathfrak m$。而 $v(M_P/M_Q)=v(t)\ge0$，该比或为 $1$ 或为正值单项式，仍在 $A$。故 $t=(M_P/M_Q)(P/M_P)/(Q/M_Q)\in A_\mathfrak m$。

**(d)** 在 $(A_n)_{\mathfrak m_n}$ 中，极大理想由 $x_n,y_n$ 生成，$y_n$ 值较小。往该局部环中加上极大理想的各元素除以 $y_n$，只需加入 $x_n/y_n=y_{n+1}$，而 $y_n=x_{n+1}$。所得环是 $A_{n+1}$ 先对 $A_n\setminus\mathfrak m_n$ 局部化；这些元素全在 $\mathfrak m_{n+1}$ 外。再对 $v$ 的中心作局部化，恰得 $(A_{n+1})_{\mathfrak m_{n+1}}$，即题求变换。

---
