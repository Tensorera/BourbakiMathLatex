## 题面

**第 1 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

令 $\mathfrak{g} = \mathfrak{sl}(2, k)$。置 $G = \operatorname{Aut}_e(\mathfrak{g})$；该群可与 $\mathbf{PSL}_2(k)$ 相识别，参见第VII章§3第1节注2。

**a)** $\mathfrak{g}$ 的每个幂零元素都 G-共轭于 $\left( \begin{array}{cc}0 & \lambda \\ 0 & 0 \end{array} \right)$（对某个 $\lambda \in k$）。这样的元素是主的当且仅当它非零。

**b)** 元素 $\begin{pmatrix}0&\lambda\\0&0\end{pmatrix},\begin{pmatrix}0&\mu\\0&0\end{pmatrix}$（其中 $\lambda,\mu\in k^{*}$）G-共轭当且仅当 $\lambda^{-1}\mu$ 是 k 中的平方。

**c)** $\mathfrak{g}$ 的每个单元素都 G-共轭于 $\left( \begin{array}{cc}1 & 0\\ 0 & -1 \end{array} \right)$。

## 解答

写 $E=E_{12}$，并采用本节约定 $[x,y]=-h$。

**(a)** 若 $x\ne0$ 幂零，则 $\ker x=\operatorname{im}x$ 是一条直线。选其上非零 $u$，再取 $v$ 使 $(u,v)$ 相对原基的行列式为 $1$。在此基中 $x=\lambda E$ 且 $\lambda\ne0$，所以共轭可在 $\mathrm{SL}_2(k)$ 中实现。零时取 $\lambda=0$。$\lambda\ne0$ 时，直接求交换子知 $\lambda E$ 在 $\mathfrak{sl}_2$ 中的中心化子为 $kE$，维数是秩 $1$，故主幂零；零的中心化子为全体，故非主。

**(b)** 若一个 $\mathrm{SL}_2$ 矩阵将 $\lambda E$ 共轭为 $\mu E$，它保持公共核线，因而形如 $\bigl(\begin{smallmatrix}a&b\\0&a^{-1}\end{smallmatrix}\bigr)$。其对 $\lambda E$ 的共轭把 $\lambda$ 乘以 $a^2$。反过来，若 $\mu/\lambda=a^2$，对角矩阵 $\operatorname{diag}(a,a^{-1})$ 即给所求。

**(c)** 此处“单元素”是某个三元组的中间分量 $h$。相应的 $\mathfrak{sl}_2$ 在 $k^2$ 上表示非平凡而完全可约，由二维只能是标准单模，故 $h$ 本征值为 $1,-1$。选相应本征基并缩放一个向量，使其行列式为 $1$，即得所需 $G$-共轭。

---
