## 题面

**a)** 设 Y 是度量空间；对每个 $y \in Y$ 与每个 $r > 0$，用 B(y;r) 表示 Y 中以 y 为中心、以 r 为半径的开球。设 $\mathfrak{S}$ 是 Y 中一族开球，其直径在 R 中组成有界集，且使得对任一两两不相交球的序列 (B(yn;r\_n))（诸球属于 $\mathfrak{S}$），有 $\lim_{n \to \infty} r_n = 0$。证明：若 M 是诸球 B $\in \mathfrak{S}$ 的并，则存在两两不相交的球 B(yn;r\_n) $\in \mathfrak{S}$ 的一个序列，使得诸球 B(yn;4r\_n) 构成 M 的一个覆盖。（若 k > 0 是诸球 B $\in \mathfrak{S}$ 的半径之集的一个上界，则对 h 用归纳法定义球族 ( $\mathfrak{F}_h$ ) 的序列：球 B(yhj;r\_hj) $\in \mathfrak{S}$，使得 $\mathfrak{F}_h$ 在属于 $\mathfrak{S}$、两两不相交且与属于诸族 $\mathfrak{F}_i$（$i < h$）的球不相交、半径介于 $(2/3)^{h+1}k$ 与 $(2/3)^h k$ 之间的（有限）球族中是极大的。）

**b)** 设 X 是可度量化局部紧空间，d 是 X 上与其拓扑相容的度量；仍用 $\mathrm{B}(x;r)$ 表示关于该度量以 x 为中心、以 r > 0 为半径的开球，并用 $\delta(\mathrm{A})$ 表示 X 的子集 A 关于度量 d 的直径。设 $\mu$ 是 X 上满足下列条件的正测度：$1^{\circ}$ 每个开球都是 $\mu$ -可积的；$2^{\circ}$ $\mu(\mathrm{B}(x;4r)) \leqslant \mathrm{K} \cdot \mu(\mathrm{B}(x;r))$，其中 K 是与 x 和 r 无关的常数 > 1；$3^{\circ}$ 若开球序列 $(\mathrm{B}_{n})$ 使得 $\lim_{n \to \infty} \mu(\mathrm{B}_{n}) = 0$，则 $\lim_{n \to \infty} \delta(\mathrm{B}_{n}) = 0$；$4^{\circ}$ 若开球序列 $(\mathrm{B}_{n})$ 使得 $\lim_{n \to \infty} \delta(\mathrm{B}_{n}) = +\infty$，则 $\lim_{n \to \infty} \mu(\mathrm{B}_{n}) = +\infty$。

设 $f \in \mathcal{L}^p(X; \mu)$ 是取值 $\geqslant 0$ 的函数（$1 < p < +\infty$）；对每个 $x \in X$，令

$$
\overline {{{{f}}}} (x) = \sup \frac {1}{\mu (\mathrm{B})} \int_ {\mathrm{B}} f (y) d \mu (y),
$$

其中 B 跑遍以 $x$ 为中心的开球组成的集。证明 $\overline{f}$ 在 $X$ 上有限且下半连续。

**c)** 设 $f^*$ 是 $f$ 的递减重排（§5 习题 29）；对 $t > 0$，令

$$
\beta_ {f} (t) = \frac {1}{t} \int_ {0} ^ {t} f ^ {*} (s) d s,
$$

它是递减连续函数，满足 $f^* \leqslant \beta_f$；有 $\beta_f(t) = o(t^{-1/p})$（当 $t$ 趋于 0 或 $+\infty$ 时）（习题 19 a)）。最后，用 $\gamma_f$ 表示 $\beta_f$ 的逆函数，它定义在区间 $]0, \beta_f(0+)[$ 上，且当 $\beta_f(0+)$ 有限时以 0 延拓到该区间之外。

对每个 $t > 0$，用 $\mathrm{M}_t$ 表示 $x \in X$ 中使 $\overline{f}(x) > t$ 者组成的集。证明 $\mu(\mathrm{M}_t) \leqslant \mathrm{K} \cdot \gamma_f(t)$。（对每个 $x \in \mathrm{M}_t$，设 $\mathrm{B}_x$ 是以 $x$ 为中心的开球，使得 $\int_{\mathrm{B}_x} f(y) d\mu(y) \geqslant t \cdot \mu(\mathrm{B}_x)$；对球族 $\mathrm{B}_x$ 应用 a)。）

$d$ ) 由 $c$ ) 推出

$$
\int \left(\overline {{f}} (x)\right) ^ {p} d \mu (x) \leqslant \mathrm{K} \left(\frac {p}{p - 1}\right) ^ {p} \int \left(f (x)\right) ^ {p} d \mu (x).
$$

（注意第一项也可写成 $\int_0^{+\infty}pt^{p - 1}\big(\mu (\mathrm{M}_t)\big)dt$，并利用 Hardy 不等式（习题 19）。）

## 解答

---
