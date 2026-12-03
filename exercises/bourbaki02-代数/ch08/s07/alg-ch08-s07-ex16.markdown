## 题面

设 $\mathrm{A}$ 是一个环。称双边理想 $\mathfrak{p}$（$\mathrm{A}$ 的）为本原理想，如果商环 $\mathrm{A} / \mathfrak{p}$ 是本原的。

a) 证明本原理想就是单 A-模的零化子。特别地，交换环的本原理想就是它的极大理想。

b) 极大双边理想是本原的；本原理想是素的（习题 15）。

c) A 的元素 x 是可逆的，当且仅当它在 A 对每个本原理想的每个商中的像都是可逆的（证明若情形如此，则 x 不含于任何极大左理想）。

d) 设 $\mathfrak{a}$ 是 A 的一个左理想。证明若有 $\mathfrak{a} + \mathfrak{p} = \mathrm{A}$（对 A 的每个本原理想 $\mathfrak{p}$），则我们有 $\mathfrak{a} = \mathrm{A}$。

e) 设 M 是一个有限生成的 A-模，满足对 A 的每个本原理想 p 有 $pM = M$。证明 M 为零（对 M 的生成元的最小个数用归纳法，并利用 d)）。

f) 设 M 是一个诺特 A-模。证明诸子模 aM（其中 a 取遍本原理想的有限乘积组成的集）的交约化为 0（利用 e)）。

## 解答

**a)** 单 $A$-模 $S$ 在商 $A/\operatorname{Ann}_A(S)$ 上是忠实单模，所以其零化子本原。反过来，商环的忠实单模拉回即给出相应零化子。交换环中的单模均形如 $A/\mathfrak m$，其中 $\mathfrak m$ 极大，得特例。

**b)** 极大真双边理想的商拟单，任取一个单模即忠实，故理想本原。若 $A/\mathfrak p$ 有忠实单模 $S$，任意两个非零双边理想 $I,J$ 满足 $JS=S$、$IS=S$，故 $(IJ)S=S\ne0$。这说明零理想在商中素，即 $\mathfrak p$ 素。

**c)** 单位的像仍为单位。若 $x$ 的各像均可逆而 $Ax\ne A$，取含 $Ax$ 的极大左理想 $L$，令 $\mathfrak p=\operatorname{Ann}(A/L)\subset L$。则 $x+\mathfrak p$ 落在真左理想 $L/\mathfrak p$，不能可逆，矛盾。故 $yx=1$ 对某个 $y$ 成立。$y$ 的各像也可逆，所以同理存在 $z$ 使 $zy=1$。由 $z=z(yx)=x$ 得 $xy=1$，故 $x$ 可逆。

**d)** 若 $\mathfrak a$ 真，取包含它的极大左理想 $L$，再取如 c) 的 $\mathfrak p\subset L$，则 $\mathfrak a+\mathfrak p\subset L$，与假设矛盾。

**e)** 非零有限生成模有极大真子模 $N$，因为任一真子模链的并无法包含全组有限生成元。对单商 $S=M/N$ 取 $\mathfrak p=\operatorname{Ann}_A(S)$，则 $\mathfrak pM\subset N$，与 $\mathfrak pM=M$ 矛盾。

**f)** 一般的左诺特假设不足。取域 $k$，令 $R=k[[t]]$、$K=k((t))$，并取
$$
A=\begin{pmatrix}K&K\\0&R\end{pmatrix},\qquad
J=\begin{pmatrix}0&K\\0&0\end{pmatrix},\qquad M=A.
$$
左正则模的上行子模是二维 $K$-空间，$A$ 通过左上角作用在其上；商是左 $R$-模 $R$。两者均诺特，故 $M$ 诺特。$J^2=0$，所以 $J$ 零化每个单模。商 $A/J=K\times R$ 的本原理想恰来自其两个分量的极大理想，因为 $R$ 局部。这使 $A$ 的全部本原理想恰为
$$
\begin{pmatrix}0&K\\0&R\end{pmatrix},\qquad
\begin{pmatrix}K&K\\0&tR\end{pmatrix}.
$$
对任一个本原理想 $\mathfrak p$，均有 $J\mathfrak p=J$，因为其右下角含某个在 $K$ 中可逆的非零标量。又 $J$ 包含于二者，故归纳得 $J$ 包含于本原理想的每个有限乘积 $\mathfrak a$。对 $M=A$ 有 $\mathfrak aM=\mathfrak a$，所以题述交至少含非零的 $J$。

---
