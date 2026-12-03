## 题面

在下面的习题中，当 E 是巴拿赫空间时，我们用 $\mathcal{C}alk(E)$ 表示卡尔金代数 $\mathcal{L}(E)/\mathcal{L}^{c}(E)$ 。用 $\pi$ 表示从 $\mathcal{L}(E)$ 到 $\mathcal{C}alk(E)$ 上的典范投影 。

若 E 是复希尔伯特空间，我们给 $\mathcal{C}alk(\mathrm{E})$ 赋以由 $\mathcal{L}(\mathrm{E})$ 的对合经取商而诱导的对合。

设 E 是复希尔伯特空间。回顾 $\mathcal{C}alk(E)$ 是星代数（习题 3）。

设 $\mathfrak{F}$ 是 $\mathbf{N}$ 上的一个非主超滤子。设 F 是 E 中沿 $\mathfrak{F}$ 弱收敛于 0 的有界序列所成的向量空间，$F_0$ 是 F 中由沿 $\mathfrak{F}$ 依范数收敛于 0 的序列组成的子空间。我们置 $\widetilde{\mathrm{H}} = \mathrm{F} / \mathrm{F}_0$ 。a) 对 F 的所有元素 $x = (x_n)$ 和 $y = (y_n)$ ，证明序列 $(\langle x_n | y_n \rangle)_{n \in \mathbf{N}}$ 沿 $\mathfrak{F}$ 收敛。用 $\langle x | y \rangle_{\mathrm{F}}$ 表示其极限。

**b)** 证明 $(x,y)\mapsto\langle x\mid y\rangle_{\mathrm{F}}$ 是 F 上的正埃尔米特形式，且 $\langle x\mid x\rangle_{F}=0$ 当且仅当 $x\in F_{0}$ ；因而这个埃尔米特形式在 $\widetilde{H}$ 上定义了一个分离的预希尔伯特空间结构。

**c)** 设 H 是由分离的预希尔伯特空间 $\widetilde{H}$ 完备化得到的希尔伯特空间。证明：对 $\mathcal{L}(E)$ 中的每个 u，都得到一个元素 $\varrho(u)$ （属于 $\mathcal{L}(H)$ ），这只需把 F 到 F 的线性映射 $(x_{n})\mapsto(u(x_{n}))$ 过渡到商。d) 映射 $u\mapsto\varrho(u)$ 诱导 C*-代数的一个等距态射 $\mathcal{C}alk(E)\to\mathcal{L}(H)$ 。

（我们以后将看到，每个 C*-代数 A 都有一个等距表示 $A \to \mathcal{L}(E)$ ，其中 E 是某个希尔伯特空间，参见 V, p. 442 的定理 2。）

## 解答

**(a, b)** 内积数列有界，而复平面中的闭有界圆盘紧 Hausdorff，因此沿超滤子有唯一极限。极限保持有限和、标量乘法、共轭以及非负性，所以所得形式为半正定的 Hermite 形式。其平方范数为 $\lim_{\mathfrak F}\|x_n\|^2$，恰在 $\|x_n\|\to_{\mathfrak F}0$ 时为零。由 Cauchy–Schwarz，零范数向量与所有向量正交，因此它在商空间上诱导内积。

**(c)** 有界算子保持沿超滤子的弱零收敛，也保持范数零收敛。逐项作用因而在商上良定义，并满足 $\|\varrho(u)\|\le\|u\|$，故延拓到完备化。逐项作用还立即给出线性、乘法与伴随相容性。

**(d)** 若 $K$ 紧，任一有界弱零超滤列的像在一个范数紧集内。其沿超滤子的范数极限必与弱极限一致，因而为零。故 $\varrho(K)=0$，并由 (c) 得 $\|\varrho(u)\|\le\|u\|_{\rm e}$。反向，若 $E$ 无限维，由第 3 题的范数公式，可递推取正交单位向量 $x_n$，使 $\|ux_n\|\ge\|u\|_{\rm e}-1/n$：在此前有限张成空间的正交补上，此算子范数至少为 $\|u\|_{\rm e}$。正交规范列弱收敛到零，故其超滤类在 $\widetilde H$ 中范数为一；其像范数至少为 $\|u\|_{\rm e}$。于是所诱导态射等距。有限维时弱超滤零收敛必范数零收敛，双方都是零代数，也符合结论。

---
