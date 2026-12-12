## 题面

**第 8 题**

设 K 是一个域。令 l 是具有基本族 $(\overline{x}_{i})_{i\in I}$ 的自由李代数，令 r 是包含于 [l, l] 中的 l 的理想，并令 g = l/r；用 $x_{i}$ 表示 $\overline{x}_{i}$ 在 g 中的像。

证明以下性质等价：

**(i)** g 是自由李代数。

**(ii)** g 以 $(x_{i})$ 为基本族（即~r = \{0\}）。

**(iii)** 对每个 g-模 M，都有 H²(g, M) = \{0\}。

**(iv)** 若 g 在 K 上平凡作用，则 $H^{2}(g, K) = \{0\}$。

（蕴含关系 (ii) $\Rightarrow$ (i) 和 (iii) $\Rightarrow$ (iv) 显然，而 (i) $\Rightarrow$ (iii) 由习题 7 得出。为证明 (iv) $\Rightarrow$ (ii)，只需证明 $\mathfrak{r} = [\mathfrak{l},\mathfrak{r}]$，参见~习题 5；否则取 $\mathfrak{h}$ 为 $\mathfrak{r}$ 的一个包含 $[\mathfrak{l},\mathfrak{r}]$ 的超平面，并注意到扩张 $\mathfrak{r} / \mathfrak{h}\to \mathfrak{l} / \mathfrak{h}\to \mathfrak{l} / \mathfrak{r} = \mathfrak{g}$ 是本质的。）

## 解答

$(ii)\Rightarrow(i)$、$(iii)\Rightarrow(iv)$ 直接成立，$(i)\Rightarrow(iii)$ 由上一题成立。只需证明最后一向。

若 $\mathfrak r\ne[\mathfrak l,\mathfrak r]$，取 $\mathfrak h\subset\mathfrak r$ 为含 $[\mathfrak l,\mathfrak r]$ 的余维一子空间。因 $[\mathfrak l,\mathfrak h]\subset[\mathfrak l,\mathfrak r]\subset\mathfrak h$，它是理想，并有中心扩张
$$
0\longrightarrow \mathfrak r/\mathfrak h\simeq K\longrightarrow
\mathfrak l/\mathfrak h\longrightarrow\mathfrak g\longrightarrow0 .
$$
取线性截面，括号与截面之差是 $K$ 值二次协循环。若 $H^2(\mathfrak g,K)=0$，调整截面即得李代数截面，所以此扩张分裂为中心直和。在中心直和中，导出代数与该中心核的交为零。可是 $\mathfrak r\subset[\mathfrak l,\mathfrak l]$，故非零的核 $\mathfrak r/\mathfrak h$ 本身包含在导出代数内，矛盾。因此 $\mathfrak r=[\mathfrak l,\mathfrak r]$，由第 5 题得 $\mathfrak r=0$。

---
