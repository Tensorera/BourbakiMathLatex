## 题面

**a)** 设 T 是局部紧空间，$(K_{\alpha})$ 是 T 的由紧集组成的局部有限覆盖。设 $\mu$ 是 T 上的正测度，$\mu_{\alpha}$ 是 $\mu$ 在 $K_{\alpha}$ 上诱导的测度。假设每个空间 $L^{\infty}(K_{\alpha}, \mu_{\alpha})$ 都具有提升性质。试证 $L^{\infty}(T, \mu)$ 具有提升性质。

**b)** 设 K 是可度量化紧空间，$\mu$ 是 K 上的正测度，$(\varpi_n)$ 是由 K 的分成可积集的有限分割组成的基本序列（第 IV 章 §5，习题 17）。对 K 的每个可积子集 A 以及每个元素 $\widetilde{f} \in \mathrm{L}^1(\mu)$，令 $\lambda_A(\widetilde{f}) = 0$（若 $\mu(A) = 0$），否则令 $\lambda_A(\widetilde{f}) = (\mu(A))^{-1} \int_{A} f d\mu$；对每个 $n$，令 $\rho_n(\widetilde{f}) = \sum_k \lambda_{A_k}(\widetilde{f}) \varphi_{A_k}$，如果

$\varpi_{n} = (\mathrm{A}_{k})$。试证序列 $(\rho_{n}(\tilde{f}))$（$\mu$-可积函数的序列）几乎处处收敛于 $f$。（先考虑 $f$ 是连续函数的情形。给定任意数 $a > 0$，再证明：所有属于至少一个分割 $\varpi_{n}$ 且满足 $a \cdot \mu(A) \leqslant \int_{A} f d\mu$ 的集 A 的并 B 是可测的，且 $\mu(B) \leqslant a^{-1} \int f d\mu$。最后对 $f$，用一列连续函数在 $\mathcal{L}^{1}$ 中逼近它。）

**c)** 试证每个可度量化紧空间都具有提升性质。（设 $\mathfrak{U}$ 是 $\mathbf{N}$ 上比 Fréchet 滤子更细的超滤子；试证 $\rho(\widetilde{f}) = \lim_{\mathfrak{U}} \rho_n(\widetilde{f})$ 是 $\mathrm{L}^{\infty}$ 的一个提升。）

**d)** 由 $a$ 与 $c$ 推出：每个可度量化局部紧空间都具有提升性质（对任何正测度均是）。

## 解答

**a)** 将局部有限的紧覆盖良序，令 $B_\alpha=K_\alpha\setminus\bigcup_{\beta<\alpha}K_\beta$。任意子族的并闭，故各 $B_\alpha$ Borel，且它们分割 $T$。对 $L^\infty(T)$ 的一类，将其限制到 $K_\alpha$ 后提升，并在 $B_\alpha$ 上用此代表。紧集只遇有限多个 $K_\alpha$，因此所得函数可测且代表原类；线性和逐点范数界均逐片成立。

**b)** 基本分割逐级加细，网格的最大直径趋零。除去各级的零测原子，对连续 $f$，原子平均趋于 $f(t)$，误差由一致连续模控制。对 $h\ge0$，首次出现平均至少为 $a$ 的正测度原子两两不交，且其并覆盖全部超阈值原子（至多补上可数个零测原子）。相加 $a\mu(A)\le\int_A h$ 得
$$
\mu\{\sup_n\rho_n(h)\ge a\}\le\|h\|_1/a
$$
（若上确界只趋近阈值，可先用更小阈值）。对一般 $f$ 取连续 $g$ 在 $L^1$ 中逼近。$\limsup_n|\rho_n(f)-f|$ 由 $\sup_n\rho_n(|f-g|)+|f-g|$ 控制，使用刚证最大不等式及 Markov 不等式，再令 $\|f-g\|_1\to0$，得几乎处处收敛。

**c)** 对每个类 $\widetilde f$ 和每点，平均值被 $\|\widetilde f\|_\infty$ 控制，故自由超滤极限存在且满足同一界。超滤极限在有界标量列上线性，由 (b) 几乎处处等于 $f$，所以可测并提升原类。

**d)** 可度量局部紧空间仿紧，承认一个局部有限的紧覆盖：先取相对紧开覆盖的局部有限开加细，再取其闭包。逐片用 (c) 和 (a) 即得。

---
