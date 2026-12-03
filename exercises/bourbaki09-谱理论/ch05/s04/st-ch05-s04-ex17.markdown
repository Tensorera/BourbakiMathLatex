## 题面

设 G 为紧群，H 为 G 的闭子群。设 $\varrho$ 为 H 在有限维希尔伯特空间 E 中的酉表示。

**a)** 设 $\pi \in \widehat{\mathbf{G}}$ 。空间 $\mathrm{Hom}_{\mathrm{G}}(\pi, \mathrm{Ind}_{\mathrm{H}}^{\mathrm{G}}(\varrho))$ 是有限维的。

**b)** 对每个 $u \in \mathrm{Hom}_{\mathrm{G}}(\pi, \mathrm{Ind}_{\mathrm{H}}^{\mathrm{G}}(\varrho))$ ，$u$ 的像含于 $\mathcal{C}(\mathrm{G};\mathrm{E})$ 在 $\mathrm{L}^2 (\mathrm{G};\mathrm{E})$ 中的像。

**c)** 存在线性映射 $\Phi$ ，它从空间 $\mathrm{Hom}_{\mathrm{G}}(\pi, \mathrm{Ind}_{\mathrm{H}}^{\mathrm{G}}(\varrho))$ 到空间 $\mathrm{Hom}_{\mathrm{H}}(\mathrm{Res}_{\mathrm{H}}^{\mathrm{G}}(\pi), \varrho)$ ，使得对每个 $u \in \mathrm{Hom}_{\mathrm{G}}(\pi, \mathrm{Ind}_{\mathrm{H}}^{\mathrm{G}}(\varrho))$ 与每个 $x \in \mathrm{E}_{\pi}$ ，$\Phi(u)(x)$ 是连续函数在 $e$ 处的值，该连续函数表示 $u(x)$ 。

**d)** 线性映射 $\Phi$ 是同构。

**e)** 假设 $\varrho$ 不可约。$\pi$ 在 $\mathrm{Ind}_{\mathrm{H}}^{\mathrm{G}}(\varrho)$ 中的重数等于 $\varrho$ 在 $\mathrm{Res}_{\mathrm{H}}^{\mathrm{G}}(\pi)$ 中的重数（弗罗贝尼乌斯互反公式，参见 A, VIII, p. 392）。

## 解答

用右 $H$ 等变模型实现诱导表示：$F(gh)=\rho(h)^{-1}F(g)$，而 $G$ 以左平移作用。

**(b)** 不可约 $\pi$ 有限维。其在 $L^2(G;E)$ 正则表示中的同型投影由有限维字符的卷积给出。与连续标量核卷积会把 $L^2(G;E)$ 送入连续函数：对各点应用 Cauchy–Schwarz，并用卷积核的平移在 $L^2$ 中连续。$u$ 的像属于 $\pi$ 同型分量，故每个元素有连续代表。该代表唯一，因为 Haar 测度在每个非空开集上为正；其 $H$ 等变关系亦由连续性从几乎处处提升到处处。

**(c, d)** 令 $T(x)=u(x)(e)$。由 $G$ 等变性，
$$
u(x)(g)=T(\pi(g^{-1})x).
$$
将 $g$ 特化为 $h\in H$ 并用右等变条件，即得 $T\pi(h)=\rho(h)T$。反过来，给定这样的 $T$，上式定义连续的、右 $H$ 等变的向量值函数，因 $G$ 紧它属于 $L^2$；并且 $x\mapsto u(x)$ 对左平移等变。两构造互逆，故得到所述线性同构。

**(a, e)** 两个系数空间均有限维，故 (d) 也给出 (a)。若 $\rho$ 不可约，则 Schur 引理把右端 Hom 维数识别为其在 $\pi|_H$ 中的重数；左端维数是 $\pi$ 在诱导表示中的重数。这就是互反公式。

---
