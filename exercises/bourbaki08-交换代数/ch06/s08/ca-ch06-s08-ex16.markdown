## 题面

**第 16 题**

设 K 为带有高度 1 赋值 v 的 Hensel 域。若 L 是 K 的无限可分代数扩张，证明 L 不可能关于延拓 v 的赋值（也记作 v）完备。（构造 L 的元素序列 ，使得 $(x_{p})$ 关于 K 的次数  趋于 $n_{p}$，且 $x_{p}$$+\infty$ 严格大于 $v(x_{p+1}-x_{p})$ 与其关于 K 的共轭元之间的差的赋值；证明序列 $x_{p}$ 是不能在 E 中收敛的 Cauchy 序列，使用习题 12 (b)。）$(x_{p})$ 是不能在 E 中收敛的 Cauchy 序列，使用习题 12 (b)。）

## 解答

固定任一正值 $\delta=v(a)$（$a\in K$）。在 $L$ 中归纳构造 $x_j$，使有限扩张 $K(x_j)$ 严格递增。已构造 $x_j$ 后，取 $z_j\in L\setminus K(x_j)$，并设 $x_{j+1}=x_j+c_j z_j$，其中 $c_j\in K^\times$ 的值充分大，使
\[
v(x_{j+1}-x_j)>\max\bigl(j\delta,\,v(x_j-x_{j-1}),\,v(x_j-\sigma x_j):\sigma x_j\ne x_j\bigr)
\]
（第一步略去前次差值）。秩一使 $K$ 中值可任意高，而 Krasner 引理表明 $K(x_j)\subset K(x_{j+1})$。又 $z_j=(x_{j+1}-x_j)/c_j$ 在后者中，故包含严格。于是其次数趋于无穷大。

这些差值递增且共尾，所以 $(x_j)$ 是 Cauchy。若极限 $x\in L$，由差值严格递增，有 $v(x-x_j)=v(x_{j+1}-x_j)$，再次应用 Krasner 引理得到 $K(x_j)\subset K(x)$ 对所有 $j$ 成立，与 $x$ 在 $K$ 上为有限次数代数元矛盾。

---
