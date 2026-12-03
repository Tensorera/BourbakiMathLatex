## 题面

设 $\mathrm{K}$ 是一个特征为 $p > 0$ 的交换域，$a$ 是 $\mathrm{K} - \mathrm{K}^p$ 的一个元素。用 A 表示（有限维）K-代数 $\mathrm{K}[\mathrm{X}] / ((\mathrm{X}^p - a)^2)$。证明 A 的根 $\mathfrak{r}$ 的平方为零，K-代数 $\mathrm{A} / \mathfrak{r}$ 同构于 K 的根式扩张 $\mathrm{L} = \mathrm{K}[\mathrm{X}] / (\mathrm{X}^{p} - a)$，且 A 不包含任何同构于 L 的 K-子代数。

## 解答

令 $f=X^p-a$。因 $a\notin K^p$，$f$ 是不可约的纯不可分多项式。故在 $A=K[X]/(f^2)$ 中，$\mathfrak r=(f)/(f^2)$ 是平方为零的理想，且商 $A/\mathfrak r\simeq K[X]/(f)=L$ 是域。非零商类的任意提升可逆，因为核平方为零，故 $\mathfrak r$ 即为 Jacobson 根。

若存在一个 $K$ 代数嵌入 $L\to A$，则 $A$ 中存在 $y$ 使 $y^p=a$。模 $\mathfrak r$ 后，$L$ 中方程 $t^p=a$ 只有一个根，即 $X$ 的像。因此 $y=\bar X+v$，其中 $\bar X$ 表示 $A$ 中的类且 $v\in\mathfrak r$。交换性及特征 $p$ 给出 $y^p=\bar X^p+v^p=\bar X^p$。然而 $\bar X^p-a$ 是 $\mathfrak r$ 中的非零元，与 $y^p=a$ 矛盾。

---
