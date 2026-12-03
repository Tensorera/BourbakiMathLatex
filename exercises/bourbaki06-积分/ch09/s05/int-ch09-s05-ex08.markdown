## 题面

设 T 是一个完备可分度量空间，d 是它的距离。对 T 的每个闭子集 F 与每个实数 a > 0，用 $F^{a}$ 表示 $x \in T$ 中使 $d(x, F) < a$ 的 x 所成的集合。给定 T 上两个有界正测度 $\lambda$ 与 $\mu$，用 $D(\lambda, \mu)$ 表示满足下列不等式的实数 a > 0 所成集合的下确界：对 T 的每个闭子集 F，$\lambda^{\bullet}(F) \leqslant \mu^{\bullet}(F^{a}) + a$，$\mu^{\bullet}(F) \leqslant \lambda^{\bullet}(F^{a}) + a$。

**a)** 证明 D 是 $\mathcal{M}_+^b$ 上的一个距离，且 $\mathrm{D}(\varepsilon_x,\varepsilon_y) = d(x,y)$ 对 T 的任意两个点 $x$ 与 $y$（满足 $d(x,y) < 1$）成立。

**b)** 设 $f$ 是 $T$ 到 $T$ 中的一个 Borel 映射（cf. TG, IX, §6, No. 3 或 GT, IX, §6, Exer. 16），$\lambda$ 是 $T$ 上的一个有界正测度。证明存在 T 上的一个有界正测度 $\mu$，使得对 T 的每个 Borel 子集 A 有 $\mu^{\bullet}(\mathrm{A}) = \lambda^{\bullet}\big(f^{-1}(\mathrm{A})\big)$。设 $a > 0$，并用 H 表示 $x \in \mathrm{T}$ 中使 $d(x, f(x)) \geqslant a$ 的 x 所成的集合；证明 H 是 T 中的 Borel 集，且 $\mathrm{D}(\lambda, \mu) \leqslant \sup (a, \lambda(\mathrm{H}))$（对 T 的每个闭子集 F，有 $\mathrm{F} \cap (\mathrm{T} - \mathrm{H}) \subset f(\mathrm{F}^a)$ 且 $\lambda^{\bullet}(\mathrm{F}) \leqslant \lambda^{\bullet}(\mathrm{F} \cap (\mathrm{T} - \mathrm{H})) + \lambda^{\bullet}(\mathrm{H})$）。

**c)** 设 $\mu$ 与 $\mu_n$（对 $n \geqslant 1$）是 $\mathbf{T}$ 上的有界正测度，使得 $\lim_{n \to \infty} \mathrm{D}(\mu_n, \mu) = 0$。证明序列 $(\mu_n)$ 紧收敛到 $\mu$（证明 $\lim_{n \to \infty} \mu_n^\bullet(\mathrm{T}) = \mu^\bullet(\mathrm{T})$，且 $\mu^\bullet(\mathrm{F}) \geqslant \limsup_{n \to \infty} \mu_n^\bullet(\mathrm{F})$（对每个闭子集 $\mathbf{F}$（$\mathbf{T}$ 的））；再按 §2, No. 6 的 Lemma 3 的方法推出 $\mu^\bullet(f) \leqslant \liminf_{n \to \infty} \mu_n^\bullet(f)$（对每个下半连续函数 $f \geqslant 0$））。

**d)** 反之，证明对每个有界正测度序列 $\mu_n$（紧收敛到 $\mu$，在 $\mathcal{M}_+^b$ 中），有 $\lim_{n \to \infty} D(\mu_n, \mu) = 0$。可以按如下方式进行：设 $\varepsilon > 0$，并设 $K$ 是一个紧子集（$T$ 的），使得 $\mu^\bullet(T - K) < \varepsilon$ 且 $\sup_{n} \mu_n^\bullet(T - K) < \varepsilon$；

构造一个有限族 $(\mathrm{B}_{i})_{1\leqslant i\leqslant p}$（由边界 $\mu$ -可忽略、直径 $\leqslant\varepsilon/2$、两两不相交且并为包含 K 的集合组成）（cf. Exer. 1）。设 f 是 T 到 T 中的一个映射，它在每个集合 $B_{1},\ldots,B_{p}$ 与 $\mathbb{C}(B_{1}\cup\cdots\cup B_{p})$ 上取常值，且 $f(\mathrm{B}_i) \subset \mathrm{B}_i$（对 $1 \leqslant i \leqslant p$）。用下列条件定义测度 $\pi_n$ 与 $\pi$：对 T 的每个 Borel 子集 A，$\pi_n^\bullet(\mathrm{A}) = \mu_n^\bullet(\overline{f}(\mathrm{A}))$ 且 $\pi^\bullet(\mathrm{A}) = \mu^\bullet(f^{-1}(\mathrm{A}))$；由 b) 推出关系式 $\mathrm{D}(\pi_n, \mu_n) \leqslant \varepsilon$，$\mathrm{D}(\pi, \mu) \leqslant \varepsilon$，并证明 $\lim_{n \to \infty} \mathrm{D}(\pi_n, \pi) = 0$。

**e)** $M_{+}^{b}$ 上的距离 D 与紧拓扑相容（注意 $M_{+}^{b}$ 对紧拓扑是可度量化的）。

## 解答

---
