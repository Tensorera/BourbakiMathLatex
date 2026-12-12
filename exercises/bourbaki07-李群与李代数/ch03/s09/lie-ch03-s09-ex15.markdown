## 题面

**第 15 题**

**(a)** 令 $x \in \mathfrak{sl}(2, \mathbf{R})$, $\Delta = \det x$. 证明

$$
e ^ {x} = \operatorname{ch} \sqrt {- \Delta}. I + \frac {\operatorname{sh} \sqrt {- \Delta}}{\sqrt {- \Delta}} \cdot x \quad \mathrm{if} \Delta <   0
$$

$$
e ^ {x} = \cos {\sqrt {\Delta}}. I + \frac {\sin {\sqrt {\Delta}}}{\sqrt {\Delta}}. x \qquad \mathrm{if} \Delta > 0.
$$

**(b)** 令 $\mathbf{H} = \mathbf{SL}(2, \mathbf{R})$. 证明 $g = \begin{pmatrix} \lambda & 0 \\ 0 & \lambda^{-1} \end{pmatrix} \in \mathbf{H}$ 是 $\exp_{\mathbf{H}}$ 的像, 当且仅当 $\lambda > 0$ 或 $\lambda = -1$. 若 $\lambda = 0$, 则所有包含 g 的单参数子群都相等.$g$

## 解答

**(a)** 由 Cayley–Hamilton，迹零的二阶矩阵满足 $x^2=-\Delta I$。将指数级数分成偶数项与奇数项，$\Delta<0$ 给双曲余弦、正弦，$\Delta>0$ 给余弦、正弦，正是题中的两个公式。$\Delta=0$ 时 $e^x=I+x$。

**(b)** 若 $\lambda>0$，取 $x=\operatorname{diag}(\log\lambda,-\log\lambda)$；若 $\lambda=-1$，取 $x=\pi\begin{pmatrix}0&-1\\1&0\end{pmatrix}$。反向当 $\lambda<0,\lambda\ne-1$ 时，对角矩阵有两个不同本征值；若它是 $e^x$，$x$ 与之交换，故必须实对角，此时其指数的两对角元都正，矛盾。

题面末句的 $\lambda=0$ 不在定义域。有效的唯一性结论是 $\lambda>0,\lambda\ne1$ 时，所有含 $g$ 的一参数子群相同：任一这样的子群的生成元皆与 $g$ 交换，故为非零的迹零实对角矩阵，指数像都是同一个正对角群。$\lambda=1$ 时是单位元，并无唯一性；$\lambda=-1$ 时也无唯一性，例如上述旋转群与其非正交对角共轭为不同的一参数子群且都含 $-I$。

---
