## 题面

**第 1 题** ¶

设 A 是环，p 是 A 的素理想，B 是有限生成 A-代数，并设 $r_{1} \subset \cdots \subset r_{m}$ 是 B 的位于 p 之上的非空递增理想序列。证明存在元素 $a \in A - p$ 与 B 的元素的一个有限族 $(y_{k})_{1 \leqslant k \leqslant q}$，具有下列性质：

**(1)** 若记 $\mathbf{B}' = \mathbf{A}[y_1, \ldots, y_q]$，且 $\mathbf{S}$ 是 $a$ 的幂所成之集，则环 $\mathbf{S}^{-1}\mathbf{B}$ 在 $\mathbf{S}^{-1}\mathbf{B}'$ 上整。

**(2)** 对每个 $i$（$1 \leqslant i \leqslant m$），存在整数 $h(i) \geqslant 0$，使得 $\mathfrak{r}_i$ 包含 $y_1, \ldots, y_{h(i)}$，且对每个多项式 $\mathbf{P} \in \mathbf{A}[\mathbf{X}_{h(i)+1}, \ldots, \mathbf{X}_q]$，关系 $\mathrm{P}(y_{h(i)+1}, \ldots, y_q) \in \mathfrak{r}_i$ 蕴涵 $\mathbf{P}$ 的所有系数都属于 $\mathfrak{p}$。

此时理想 $\mathfrak{r}_i\cap \mathbf{B}'$ 由 $\mathfrak{p}$ 与诸 $y_{k}$（其中 $k\leqslant h(i)$）生成。（对 $m$ 用归纳法，从而化归为 $m = 1$ 的情形。然后设 $\mathfrak{r} = \mathfrak{r}_1\alpha$；对 A-代数 B 的生成元个数 $n$ 用归纳法。设 $(x_{i})_{1\leqslant i\leqslant n}$ 是这样一个生成系，$\mathfrak{s}$ 是 $\mathrm{A}[\mathrm{X}_1,\dots ,\mathrm{X}_n]$ 中由满足 $\mathrm{P}(x_1,\ldots ,x_n)\in \mathfrak{r}$ 的那些 P 组成的理想；则 $\mathfrak{s}\supset \mathfrak{pA}[\mathrm{X}_1,\ldots ,\mathrm{X}_n]$；按 $\mathfrak{s}$ 是否等于 $\mathfrak{pA}[\mathrm{X}_1,\ldots ,\mathrm{X}_n]$ 区分两种情形。在第二种情形，存在多项式 $\mathrm{Q}\in \mathrm{A}[\mathrm{X}_1,\ldots ,\mathrm{X}_n]$，它的所有系数都不在 $\mathfrak{p}$ 中，且它属于 $\mathfrak{s}$。证明可以确定整数 $m_i$（$2\leqslant i\leqslant n$），使得当记 $x_1' = \mathrm{Q}(x_1,\ldots ,x_n),x_i' = x_i - x_1^{m_i}$（$2\leqslant i\leqslant n$）时，存在元素 $b\in \mathrm{A} - \mathfrak{p}$，使 $bx_{1}$ 在 $\mathrm{C} = \mathrm{A}[x_2',\ldots ,x_n']$ 上整；把归纳假设应用于 A-代数

$$
\mathrm{B} _ {1} = \mathrm{A} [ x _ {2} ^ {\prime}, \dots , x _ {n} ^ {\prime} ]
$$

以及理想 $\mathfrak{r} \cap \mathbf{B}_1$。）

## 解答

---
