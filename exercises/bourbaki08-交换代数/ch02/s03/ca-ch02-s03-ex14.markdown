## 题面

**第 14 题**

设 A 是一个环，它不必交换，且其 Jacobson 根 m 使得 A/m 是一个域；设 M 是一个有限生成自由 A-模。

**(a)** 设 $\mathbf{M}'$ 是另一个有限生成自由 A-模，$u: \mathbf{M} \to \mathbf{M}'$ 是一个同态，使得 $u(\mathbf{M})$ 是 $\mathbf{M}'$ 的一个直因子；数 $\dim(\mathbf{M})$ 称为 $u$ 的秩，记作 $\operatorname{rg}(u)$ 。对这样的同态，$\operatorname{Ker}(u)$ 是 $\mathbf{M}$ 的直因子，且 $\operatorname{rg}(u) = \dim(\mathbf{M}) - \dim(\operatorname{Ker}(u))$ ；为使 $u$ 是单射（相应地满射），必须且只需 $\operatorname{rg}(u) = \dim(\mathbf{M})$ （相应地 $\operatorname{rg}(u) = \dim(\mathbf{M}')$ ）。转置 $^t u$ 使得 $^t u(\mathbf{M}'*)$ 是 $\mathbf{M}^*$ 的直因子，且 $\operatorname{rg}(^t u) = \operatorname{rg}(u)$ 。

**(b)** 设 $n = \dim(\mathbf{M})$ 。$\mathbf{M}$ 的维数为 1（相应地 $n - 1$ ）的直因子称为直线（相应地超平面）。一个异于恒等映射的自同构 $u \in \mathbf{GL}(\mathbf{M})$ 称为一个平延，如果存在超平面 $\mathbf{H}$ 含于 $\mathbf{M}$ ，它的所有元素在 $u$ 下不变；这时 $u(x) = x + a\phi(x)$ ，其中 $\phi$ 是 $\mathbf{M}$ 上的一个线性形式，使得 $\mathbf{H} = \operatorname{Ker}(\phi)$ ，而 $a \in \mathbf{H}$ ；证明其逆。若 $\mathbf{A}$ 交换，证明每个行列式为 1 的自同构 $u \in \mathbf{GL}(\mathbf{M})$ 都是平延之积（注意，在 $u$ 关于 $\mathbf{M}$ 的任意一组基的矩阵中，每一列至少含有 $\mathbf{A}$ 的一个可逆元素，且形如 $I + E_{ij} (i \neq j)$ 的矩阵是一个平延的矩阵）。

**(c)** 给出一个自同构 $u \in \mathbf{GL}(\mathbf{M})$ 的例子，使 $1 - u$ 的核不是 $\mathbf{M}$ 的直因子（取 $\mathbf{A}$ 为局部环 $\mathbf{K}[[\mathbf{X}]]$ ，即域 $\mathbf{K}$ 上一个未定元的形式幂级数环，并取 $\mathbf{M} = \mathbf{A}$ ）。

**(d)** 给出 M 的直因子 N、P（必然是自由的）的例子，使得 $N + P$ 与 $N \cap P$ 都不是 M 的直因子。（取 A = K[X]/(X²)，其中 K 是一个域，M = A²。）

## 解答

因 $A/J(A)$ 是除环，每个模 Jacobson 根可逆的元素在 $A$ 中已可逆，所以 $A$ 是第 1 题意义的局部环。以下对左模写标量在左。

**(a)** 题面的秩定义应为 $\operatorname{rg}(u)=\dim_A u(M)$。该像是 $M'$ 的直因子，故为有限生成投射模，按第 3 题是自由的。满射 $M\to u(M)$ 分裂，给出 $M=\ker u\oplus L$，其中 $u|_L$ 同构到 $u(M)$。补模也有限自由，比较秩即得 $\operatorname{rg}(u)=\dim M-\dim\ker u$。由此得单射判准；在 $M'$ 的直和分解中，像与 $M'$ 等秩恰使其补模秩零，得到满射判准。取对偶（成为右模），转置在对偶直和中仍是一个同构块及零块，故其像为直因子且秩相同。

**(b)** 若 $u$ 逐点固定超平面 $H$，选 $M=H\oplus Ae$，令 $\phi(h+se)=s$。则 $u(x)=x+\phi(x)a$，其中 $a=u(e)-e$（对右模可写 $a\phi(x)$）。但 $a\in H$ 需要 $u$ 在 $M/H$ 上诱导恒等，这不能由逐点固定 $H$ 单独推出。例如在 $\mathbb Q^2$ 上，$\operatorname{diag}(1,2)$ 固定第一坐标线，仍在商上乘 $2$。在加上商上恒等的条件后，$a\in H$。反之，若 $\phi$ 满射、$a\in\ker\phi$ 且 $a\ne0$，则增量 $T:x\mapsto\phi(x)a$ 平方为零，故 $1+T$ 可逆并固定超平面 $\ker\phi$，在商上诱导恒等。

对交换的局部环，任一可逆矩阵的首列至少一个坐标为单位（模极大理想后可逆）。用带符号的换行及行加法可选单位主元并清去该列其他坐标，继以列加法清去第一行其他坐标。归纳将矩阵化为单位对角矩阵。所有行列加法由 $1+cE_{ij}$ 给出，这是上述平延；带符号的行交换也由这些矩阵实现，因为在两个坐标上
$$
w(a)=(1+aE_{12})(1-a^{-1}E_{21})(1+aE_{12})
=\begin{pmatrix}0&a\\-a^{-1}&0\end{pmatrix}.
$$
且 $w(a)w(-1)=\operatorname{diag}(a,a^{-1})$。行列式保持为 $1$，故最终对角元的积为 $1$，这样的对角矩阵可由各坐标与最后坐标之间的 $\operatorname{diag}(a,a^{-1})$ 逐一相乘得到。因此原矩阵是平延之积；$n=1$ 时只有恒等。

**(c)** 题给 $k[[X]]$ 为整环，在 $M=A$ 上非恒等自同构的 $1-u$ 是非零标量乘法，其核为零，故不能用这个提示得到反例。取 $A=k[\epsilon]/(\epsilon^2)$、$M=A$，令 $u$ 为乘 $1+\epsilon$。它可逆，而 $1-u$ 的核为 $(\epsilon)$，是非零真理想。局部环的正则模没有非零真直因子，因为直因子对应幂等元，故此核不是直因子。

**(d)** 沿用 $A=k[\epsilon]/(\epsilon^2)$，在 $M=Ae_1\oplus Ae_2$ 取 $N=Ae_1$、$P=A(e_1+\epsilon e_2)$，两者均以 $Ae_2$ 为补。它们的交为 $(\epsilon)e_1$，是被 $\epsilon$ 湮灭的非零模，故不自由，从而不是直因子。和为 $Ae_1\oplus(\epsilon)e_2$，所取的商是 $A/(\epsilon)$，也不自由，所以和不能是直因子。

---
