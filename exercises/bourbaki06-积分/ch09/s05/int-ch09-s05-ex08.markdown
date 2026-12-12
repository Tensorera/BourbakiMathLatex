## 题面

设 T 是一个完备可分度量空间，d 是它的距离。对 T 的每个闭子集 F 与每个实数 a > 0，用 $F^{a}$ 表示 $x \in T$ 中使 $d(x, F) < a$ 的 x 所成的集合。给定 T 上两个有界正测度 $\lambda$ 与 $\mu$，用 $D(\lambda, \mu)$ 表示满足下列不等式的实数 a > 0 所成集合的下确界：对 T 的每个闭子集 F，$\lambda^{\bullet}(F) \leqslant \mu^{\bullet}(F^{a}) + a$，$\mu^{\bullet}(F) \leqslant \lambda^{\bullet}(F^{a}) + a$。

**a)** 证明 D 是 $\mathcal{M}_+^b$ 上的一个距离，且 $\mathrm{D}(\varepsilon_x,\varepsilon_y) = d(x,y)$ 对 T 的任意两个点 $x$ 与 $y$（满足 $d(x,y) < 1$）成立。

**b)** 设 $f$ 是 $T$ 到 $T$ 中的一个 Borel 映射（cf. TG, IX, §6, No. 3 或 GT, IX, §6, Exer. 16），$\lambda$ 是 $T$ 上的一个有界正测度。证明存在 T 上的一个有界正测度 $\mu$，使得对 T 的每个 Borel 子集 A 有 $\mu^{\bullet}(\mathrm{A}) = \lambda^{\bullet}\big(f^{-1}(\mathrm{A})\big)$。设 $a > 0$，并用 H 表示 $x \in \mathrm{T}$ 中使 $d(x, f(x)) \geqslant a$ 的 x 所成的集合；证明 H 是 T 中的 Borel 集，且 $\mathrm{D}(\lambda, \mu) \leqslant \sup (a, \lambda(\mathrm{H}))$（对 T 的每个闭子集 F，有 $\mathrm{F} \cap (\mathrm{T} - \mathrm{H}) \subset f(\mathrm{F}^a)$ 且 $\lambda^{\bullet}(\mathrm{F}) \leqslant \lambda^{\bullet}(\mathrm{F} \cap (\mathrm{T} - \mathrm{H})) + \lambda^{\bullet}(\mathrm{H})$）。

**c)** 设 $\mu$ 与 $\mu_n$（对 $n \geqslant 1$）是 $\mathbf{T}$ 上的有界正测度，使得 $\lim_{n \to \infty} \mathrm{D}(\mu_n, \mu) = 0$。证明序列 $(\mu_n)$ 紧收敛到 $\mu$（证明 $\lim_{n \to \infty} \mu_n^\bullet(\mathrm{T}) = \mu^\bullet(\mathrm{T})$，且 $\mu^\bullet(\mathrm{F}) \geqslant \limsup_{n \to \infty} \mu_n^\bullet(\mathrm{F})$（对每个闭子集 $\mathbf{F}$（$\mathbf{T}$ 的））；再按 §2, No. 6 的 Lemma 3 的方法推出 $\mu^\bullet(f) \leqslant \liminf_{n \to \infty} \mu_n^\bullet(f)$（对每个下半连续函数 $f \geqslant 0$））。

**d)** 反之，证明对每个有界正测度序列 $\mu_n$（紧收敛到 $\mu$，在 $\mathcal{M}_+^b$ 中），有 $\lim_{n \to \infty} D(\mu_n, \mu) = 0$。可以按如下方式进行：设 $\varepsilon > 0$，并设 $K$ 是一个紧子集（$T$ 的），使得 $\mu^\bullet(T - K) < \varepsilon$ 且 $\sup_{n} \mu_n^\bullet(T - K) < \varepsilon$；

构造一个有限族 $(\mathrm{B}_{i})_{1\leqslant i\leqslant p}$（由边界 $\mu$ -可忽略、直径 $\leqslant\varepsilon/2$、两两不相交且并为包含 K 的集合组成）（cf. Exer. 1）。设 f 是 T 到 T 中的一个映射，它在每个集合 $B_{1},\ldots,B_{p}$ 与 $\mathbb{C}(B_{1}\cup\cdots\cup B_{p})$ 上取常值，且 $f(\mathrm{B}_i) \subset \mathrm{B}_i$（对 $1 \leqslant i \leqslant p$）。用下列条件定义测度 $\pi_n$ 与 $\pi$：对 T 的每个 Borel 子集 A，$\pi_n^\bullet(\mathrm{A}) = \mu_n^\bullet(\overline{f}(\mathrm{A}))$ 且 $\pi^\bullet(\mathrm{A}) = \mu^\bullet(f^{-1}(\mathrm{A}))$；由 b) 推出关系式 $\mathrm{D}(\pi_n, \mu_n) \leqslant \varepsilon$，$\mathrm{D}(\pi, \mu) \leqslant \varepsilon$，并证明 $\lim_{n \to \infty} \mathrm{D}(\pi_n, \pi) = 0$。

**e)** $M_{+}^{b}$ 上的距离 D 与紧拓扑相容（注意 $M_{+}^{b}$ 对紧拓扑是可度量化的）。

## 解答

**a)** 非负性和对称性直接成立；充分大的 $a$ 总是可用，因两测度有界。若 $D(\lambda,\mu)=0$，令 $a$ 趋零并用 $F^a\downarrow F$ 的从上连续性，得到两测度在所有闭集上一致，故相等。为证三角不等式，先注意闭集不等式可推广至任一开集 $O$：在 $O$ 内取紧集 $K$，以 $K^a\subset O^a$ 控制不等式右边，再用内正则性对 $K$ 取上确界。若 $a$ 可用于 $\lambda,\mu$，$b$ 可用于 $\mu,\rho$，则
\[
\lambda(F)\le\mu(F^a)+a\le\rho((F^a)^b)+a+b\le\rho(F^{a+b})+a+b,
\]
反向同理，取下确界得三角不等式。对两个 Dirac 测度，若 $a>d(x,y)$ 则每个闭集中一个点的存在意味着另一个点落入其 $a$ 邻域；而 $a<d(x,y)<1$ 时取 $F=\{x\}$ 即违反不等式。故给定距离小于 1 时 $D=d(x,y)$。

**b)** $f$ 为 Borel 映射，故像公式定义有限 Borel 正测度。它由紧集内正则：对任一 Borel $A$，先在 $f^{-1}(A)$ 中以紧集逼近其 $\lambda$ 测度，再用 Lusin 定理进一步取 $f$ 连续的紧子集 $K$；此时 $f(K)\subset A$ 是紧集，其像测度不小于 $\lambda(K)$。因此得到本章意义下的 $\mu$。函数 $x\mapsto d(x,f(x))$ 为 Borel，因为 $T$ 有可数基，$x\mapsto(x,f(x))$ 是 Borel 映射。对同一 $H=\{d(x,f(x))\ge a\}$，在 $T\setminus H$ 上有 $d(x,f(x))<a$，故
\[
F\setminus H\subset f^{-1}(F^a),\qquad f^{-1}(F)\setminus H\subset F^a.
\]
这是题面第一处包含式的正确原像写法。于是 $\lambda(F)\le\mu(F^a)+\lambda(H)$ 与 $\mu(F)\le\lambda(F^a)+\lambda(H)$。取任意 $b>\max(a,\lambda(H))$ 为距离中的可用参数，再让 $b$ 下降，得所求。

**c)** 取可用参数 $a_n\to0$。对 $F=T$，质量之差至多 $a_n$。对任意闭集 $F$ 及 $\delta>0$，充分大 $n$ 有 $\mu_n(F)\le\mu(F^\delta)+a_n$，再令 $\delta\downarrow0$ 得 $\limsup_n\mu_n(F)\le\mu(F)$。用质量收敛转为开集的 $\liminf$ 下界。若 $u\ge0$ 下半连续，$\{u>r\}$ 开，故由分层公式及 Fatou，
\[
\int u\,d\mu=\int_0^\infty\mu(u>r)\,dr\le\liminf_n\int u\,d\mu_n .
\]
对连续有界实 $u$，将其与某常数的差分别用同一不等式，并用质量收敛，可知 $\mu_n(u)\to\mu(u)$，即紧收敛。

**d)** 用 Prokhorov 定理取题中的统一紧集 $K$。以有限个边界 $\mu$ 零且直径不超过 $\varepsilon/2$ 的开集覆盖 $K$，逐个减去前项，得到所需不交 Borel 集 $B_i$（略去空集）。这些集和其并的补集仍边界 $\mu$ 零，故其 $\mu_n$ 质量都收敛到对应 $\mu$ 质量。按题意定义有限值 Borel 映射 $f$，并取 $\pi_n=f_*\mu_n,\ \pi=f_*\mu$。所有 $x\in K$ 有 $d(x,f(x))<\varepsilon$，故 **b)** 给 $D(\pi_n,\mu_n),D(\pi,\mu)\le\varepsilon$。在固定有限像集上，各点质量收敛，所以 $\|\pi_n-\pi\|_{\rm TV}\to0$，并且 $D(\pi_n,\pi)\le\|\pi_n-\pi\|_{\rm TV}$。三角不等式给 $\limsup_n D(\mu_n,\mu)\le2\varepsilon$，令 $\varepsilon\to0$。

**e)** 本节证明紧拓扑可度量化，因此两边均是由序列判定闭集的拓扑。**c)**、**d)** 表明收敛序列及其极限完全相同，故拓扑相同。

---
