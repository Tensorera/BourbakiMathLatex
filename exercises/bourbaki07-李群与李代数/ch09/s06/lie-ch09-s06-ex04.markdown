## 题面

**第 4 题**

设 $\mathrm{X}$ 是一个 $\mathrm{C}^{\infty}$ 类微分流形。在本习题及以下诸习题中，我们将用 $\mathrm{H}(\mathrm{X})$ 简单地表示分次 $\mathbf{R}$-空间 $\mathrm{H}(\Omega (\mathrm{X}))$。

**a)** 证明 $\Omega(\mathrm{X})$ 是一个结合且反交换的分次微分代数（《代数学》（Algèbre）第 X 章第~183 页，习题 18）。由此推出 $\mathrm{H}(\mathrm{X})$ 具有一个自然的结合且反交换的分次代数结构。

**b)** 若 X 连通且维数为 p，则 $\mathrm{H}^{i}(\mathrm{X}) = 0$（对 i > p），且 $\dim_{\mathbf{R}} \mathrm{H}^{0}(\mathrm{X}) = 1$。此外，若 X 是紧的，则空间 $\mathrm{H}^{p}(\mathrm{X})$ 的维数为 1（利用《微分流形与解析流形，结果》，11.2.4）。

**c)** 设 Y 是另一个 $C^{\infty}$ 类流形，$f: X \to Y$ 是一个 $C^{\infty}$ 类映射。映射 $f^{*}: \Omega(Y) \to \Omega(X)$ 是一个复形态射（《微分流形与解析流形，结果》，8.3.5）；证明 $\mathrm{H}(f^{*}) : \mathrm{H}(Y) \to \mathrm{H}(X)$ 是一个代数态射。

**d)** 假定给定了 G 在 X 上的一个 $C^{\infty}$ 类作用律。证明由不变形式组成的子复形 $\Omega(\mathrm{X})^{\mathrm{G}}$ 是 $\Omega(\mathrm{X})$ 的一个子代数。由此推出定理 2 中定义的映射 $\mathrm{H}(i):\mathrm{H}(\Omega(\mathrm{X})^{\mathrm{G}})\to\mathrm{H}(\mathrm{X})$ 是分次代数的一个同构。

**e)** 证明 $(\operatorname{Alt}(\mathfrak{g}))^{\mathrm{G}}$ 是 $\operatorname{Alt}(\mathfrak{g})$ 的一个子代数，且分次代数 $\operatorname{H}(\operatorname{G})$ 与之同构。

## 解答

**a)** 微分形式的外积结合，且齐次元满足 $\alpha\wedge\beta=(-1)^{pq}\beta\wedge\alpha$，外微分满足 $d^2=0$ 及
$d(\alpha\wedge\beta)=d\alpha\wedge\beta+(-1)^p\alpha\wedge d\beta$。
故闭形式成分次子代数，恰当形式在其中成分次理想，外积自然下降到上同调。

**b)** 因 $p$ 维切空间中没有次数大于 $p$ 的形式，高次上同调消失。闭零形式在连通流形上是常数，所以零次维数为一。对于紧连通无边界流形，实系数顶次上同调在可定向时由积分同构于 $\mathbb R$，在不可定向时为零（例如用定向双覆盖及顶次类在换页下变号）。因此原题最后还需可定向条件，反例为 $\mathbb{RP}^2$。

**c)** 拉回同时保持外积、单位元并与 $d$ 交换，故在上同调上诱导分次代数态射。

**d)** 对任何 $g\in G$，其作用映射的拉回都保持外积和 $d$，所以不变形式给出微分子代数。定理 2 断言包含映射诱导上同调同构，而该映射也保持外积，故是分次代数同构。

**e)** 把双不变形式在单位元取值，它们与 $\operatorname{Alt}(\mathfrak g)^G$ 逐次同构，外积相容；后者也由伴随作用保持外积而为子代数。将定理 2 应用于 $G\times G$ 在 $G$ 上的左右平移作用，得到双不变形式计算全部上同调。反演把双不变 $p$ 形式仍送到双不变形式，在单位元乘以 $(-1)^p$。它与 $d$ 交换，而在次数 $p+1$ 乘以 $(-1)^{p+1}$，故双不变形式的微分恒为零。于是上同调恰与所述子代数同构。

---
