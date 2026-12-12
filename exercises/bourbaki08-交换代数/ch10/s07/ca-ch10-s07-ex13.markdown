## 题面

**第 13 题**

设 $k$ 为域，A 为一个本质有限型 $k$-代数。证明 A 是 Grothendieck 环（化为 A 是 $k$ 上有限个未定元的多项式环的局部环的情形；利用前一习题，再化为证明：对每个素理想 $\mathfrak{r}$（属于 $\mathrm{A}[\mathrm{T}_1,\ldots ,\mathrm{T}_n]$）、$\mathrm{A}[\mathrm{T}_1,\ldots ,\mathrm{T}_n]$ 在包含 $\mathfrak{r}$ 的极大理想处的每个局部环 C，以及每个理想 $\mathfrak{q}$（属于完备化环 $\widehat{\mathrm{C}}$，满足 $\mathrm{C}\cap \mathfrak{q} = \mathfrak{r}\mathrm{C}$），环 $(\widehat{\mathrm{C}})_q / \mathfrak{r}(\widehat{\mathrm{C}})_q$ 都是正则的。为此可利用第 9 节定理 3）。

## 解答

用常用的优良环定理可直接证明：任一域是优良环，有限型代数及其任意局部化仍优良；优良环的形式纤维几何正则。故题中的本质有限型代数是 $G$ 环。这里使用的是对任意域（包括不完全域）的定理。按题述局部表述，令 $C$ 为多项式环的相应局部环。$C$ 同样是 $G$ 环，故 $\widehat C$ 在 $\mathfrak rC$ 的形式纤维几何正则，特别其在 $\mathfrak q$ 的局部化 $(\widehat C)_\mathfrak q/\mathfrak r(\widehat C)_\mathfrak q$ 正则，这也验证提示所要求的环。参见 [有限型扩张的优良性](https://stacks.math.columbia.edu/tag/07QS)。

---
