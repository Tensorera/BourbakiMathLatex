## 题面

**第 9 题**

用 $m: \mathrm{G} \times \mathrm{G} \to \mathrm{G}$ 表示满足 $m(g, h) = gh$（对 $g, h$，属于 $\mathrm{G}$）的映射。把 $\mathrm{H}(\mathrm{G} \times \mathrm{G})$ 与 $\mathrm{H}(\mathrm{G})^g \otimes \mathrm{H}(\mathrm{G})$ 等同起来（习题 7 b)），于是 $m^*$ 定义了一个代数同态 $c: \mathrm{H}(\mathrm{G}) \to \mathrm{H}(\mathrm{G})^g \otimes \mathrm{H}(\mathrm{G})$。

**a)** 证明 $(\mathrm{H}(\mathrm{G}), c)$ 是一个反交换且反余交换的分次左双代数（注意映射 $g \mapsto g^{-1}$ 在 $\mathrm{H}^{p}(\mathrm{G})$ 上诱导乘以 $(-1)^{p}$）。

**b)** 设 $\mathrm{P}(\mathrm{G})$ 是 $\mathrm{H}(\mathrm{G})$ 中由本原元素组成的分次子空间；由习题 8 推出存在分次双代数的一个同构 $\Lambda(\mathrm{P}(\mathrm{G})) \to \mathrm{H}(\mathrm{G})$。

**c)** 证明 $\dim_{\mathbf{R}}\mathrm{P}(\mathrm{G})=r$（利用习题 6 b)）。

$d$ ) 推出多项式 $\sum_{i\geq 0}b_i(\mathrm{G})\mathrm{X}^i$ 具有如下形状

$$
(1 + \mathrm{X}) ^ {c} \prod_ {i = 1} ^ {l} (1 + \mathrm{X} ^ {2 k _ {i} + 1}),
$$

其中 c 是 $\mathrm{C}(\mathrm{G})$ 的维数，l 是 $\mathrm{D}(\mathrm{G})$ 的秩，诸 $k_{i}$ 是 $\geq 1$ 的整数；我们有 $k_{1} + \cdots + k_{l} = \frac{1}{2}\mathrm{Card}\mathrm{R}(\mathrm{G},\mathrm{T})$$^{12}$。

**原书注 12** 整数 $k_{i}$ 事实上是 $\mathrm{R}(\mathrm{G},\mathrm{T})$ 的指数。参见 J. LERAY, Sur l'homologie des groupes de Lie, des espaces homogènes et des espaces fibrés principaux, Colloque de Topologie de Bruxelles (1950), pp. 101-115.

## 解答

**a)** 群乘法的结合律与单位元分别给出余结合律与余单位。由拉回的乘法性和习题 7 b)，$c$ 是到斜张量积的分次代数态射。外积本身分次反交换。为证反余交换，设 $\iota(g)=g^{-1}$，$\sigma$ 为交换直积两坐标的映射。恒等式 $\iota\circ m=m\circ\sigma\circ(\iota\times\iota)$ 在上同调上给出相应关系。习题 4 e) 的双不变代表表明 $\iota^*$ 在次数 $p$ 乘以 $(-1)^p$（于单位元处即指标符号）。因此在总次数 $p$ 上，两次反演同样乘以 $(-1)^p$，两侧消去此因子，便有 $c=\sigma^*c$。$\sigma^*$ 正是斜换位。

**b)** $H^0(G)=\mathbb R$ 且 $H^p(G)=0$ 当 $p>\dim G$。故由习题 8 的连通情形，包含本原部分给出分次双代数同构 $\Lambda(P(G))\simeq H(G)$。

**c)** 外代数总维数为 $2^{\dim P(G)}$，另一方面习题 6 b) 给总维数 $2^r$，故 $\dim P(G)=r$。

**d)** 次数一全部本原，因为约化余乘法只能取两个正次数的和。因此习题 5 a) 给出恰有 $c$ 个次数一的本原基元。剩下 $r-c=l$ 个全是大于一的奇次数，记作 $2k_i+1$。外代数的分次计数给出题列乘积。最高非零次数等于本原基元次数之和，且由习题 5 a) 等于 $\dim G=r+|R|$。故 $c+\sum_i(2k_i+1)=r+|R|$，即 $\sum_i k_i=|R|/2$。

---
