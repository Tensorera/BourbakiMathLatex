## 题面

设 Y 是非空紧空间，R 是 $\mathcal{C}(\mathrm{Y};\mathbf{R})$ 的一个线性子空间，它包含常数、分离 Y 的点且是格序的（换言之，是一个 Riesz 空间）。

**a)** 设 $\mathcal{N}$ 是 $\mathcal{R}$ 的一个极大孤立子空间（第二章，§1 习题 4）；试证存在一个且仅一个点 $y_0$ ，使正线性形式 $\varphi : f \mapsto f(y_0)$

在 $\mathcal{R}$ 上是格的（第二章，§2 习题 5 b)），且 $\mathcal{N} = \overline{\varphi}(0)$ 。（为看出 Y 中至少存在一点，使满足 $f \geqslant 0$ 且属于 $\mathcal{N}$ 的所有函数在该点为零，用反证法，证明在相反的情形下，顾及 Y 的紧性以及 R 中序关系的定义，将有 N = R。为证明 Y 中使 N 中所有函数都为零的点所成之集 $Z(N)$ 化为单独一点，利用下述事实：N 是 R 中的一个超平面（第二章，§2 习题 5），以及 R 分离 Y 的点且包含常数。）

**b)** 在 $a$ ) 的假设下，试证 $y_0 \in \check{\mathrm{S}}_{\mathcal{R}}(\mathrm{Y})$ 。（令 $\mathrm{S} = \check{\mathrm{S}}_{\mathcal{R}}(\mathrm{Y})$ ，注意 $\mathcal{R}'$ （$\mathcal{C}(\mathrm{S}; \mathbf{R})$ 中由限制到 $\mathrm{S}$ 上的 $\mathcal{R}$ 中函数所构成的子空间）作为序向量空间典范地同构于 $\mathcal{R}$ （习题 6 c)），并且借助 $f \mapsto f|\mathrm{S}$ 的逆同构，正线性形式 $f \mapsto f(y_0)$ 给出 $\mathcal{R}'$ 上的一个格的正线性形式；然后把 $a$ ) 应用于 $\mathcal{R}'$ 。）

**c)** 对每个孤立子空间 $\mathcal{N}_0 \neq \mathcal{R}$ ，试证存在极大孤立子空间 $\mathcal{N} \supset \mathcal{N}_0$ 。（利用下述事实：若一个孤立子空间包含一个常数函数 $\neq 0$ ，则它等于 $\mathcal{R}$ 。）

**d)** 设 $\mathbf{Z}$ 是诸集 $\mathbf{Z}(\mathcal{N})$ （每个都化为一点）之并，其中 $\mathcal{N}$ 取遍 $\mathcal{R}$ 的极大孤立子空间所成之集；试证 $\mathbf{Z} = \check{\mathbf{S}}_{\mathcal{R}}(\mathbf{Y})$ 。（首先证明 $\mathbf{Z}$ 是闭的，注意若 $y \notin \mathbb{Z}$ ，则线性形式 $f \mapsto f(y)$ 在 $\mathcal{R}$ 上不是格的，从而（利用第二章，§2 习题 5 b)）线性形式 $f \mapsto f(y')$ 对一切点 $y'$ （充分接近 $y$ 者）也不是格的。然后利用第 3 号命题 7，证明每个函数 $f_0 \in \mathcal{R}$ 的下确界 $\alpha$ （在 $\mathbf{Y}$ 中取的）在 $\mathbf{Z}$ 的至少一个点上达到；为此，令 $\mathrm{M} = f_0^{-1}(\alpha)$ ，考虑子空间 $\mathcal{N}_0$ ，它由函数 $f \in \mathcal{R}$ （形如 $f_1 - f_2$ ）组成。

$\mathrm{M} = \overline{f}_0(\alpha)$ ，考虑子空间 $\mathcal{N}_0$ ，它由函数 $f \in \mathcal{R}$ （形如 $f_1 - f_2$ ，其中 $f_1 \geqslant 0$ ，$f_2 \geqslant 0$ ，且 $f_1$ 与 $f_2$ 在 $\mathrm{M}$ 上为零）组成；证明 $\mathcal{N}_0$ 是孤立的，并利用 $c$ 。）

## 解答

---
