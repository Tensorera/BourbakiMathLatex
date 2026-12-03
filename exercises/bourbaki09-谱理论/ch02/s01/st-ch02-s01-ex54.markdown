## 题面

在第 II 章的所有习题中，我们按照 II，第 236 页推论 3，把 $R^{n}$（相应地，$(\mathbf{R}/\mathbf{Z})^{n}$、$Z^{n}$）的对偶与 $R^{n}$（相应地，$Z^{n}$、$(\mathbf{R}/\mathbf{Z})^{n}$）等同。对 $R^{n}$ 中的 x 与 y，我们记 $x \cdot y = \sum_{i} x_{i} y_{i}$。我们置 T = R/Z，并给 T 赋以其实 Lie 群结构（LIE，III，第 105 页，命题 11）。我们常把函数 f 的 Fourier 变换记作 $\widehat{f}$。

对每个非零实数 t，我们记 $s(t) = t/|t|$，并置 $s(0) = 0$（符号函数）。

若 E 是一个拓扑向量空间，$(x_{h})_{h\in\mathbf{Z}}$ 是 E 的元素的一个族，我们称通项为 $x_{h}$ 的级数在 E 中对称收敛到 $x\in E$，如果序列 $(s_{n})_{n\geqslant1}$（由

$$
s _ {n} = \sum_ {- n \leqslant h \leqslant n} x _ {h}
$$

所定义）在 E 中收敛到 $x$。

局部紧拓扑空间 X 上的概率测度是总质量为 1 的正测度。我们用 $\mathcal{P}(\mathrm{X})$ 表示 X 上概率测度所成的集合。

除另有说明外，G 表示一个局部紧交换拓扑群。

假设 G 不是紧的。设 $\widehat{G}_{d}$ 是赋以离散拓扑的对偶群 $\widehat{G}$，而 $\widetilde{G}$ 是 $\widehat{G}_{d}$ 的对偶群；它是一个紧拓扑群。

**a)** 使 $x \in \mathrm{G}$ 对应特征标 $\chi \mapsto \chi(x)$ 的映射是 $\mathrm{G}$ 到 $\widetilde{\mathrm{G}}$ 中的一个连续单同态；其像在 $\widetilde{\mathrm{G}}$ 中稠密。

从现在起我们把 G 等同于 $\widetilde{G}$ 的一个子集。

**b)** 设 K 是一个紧拓扑群，$\varphi\colon\mathrm{G}\to\mathrm{K}$ 是一个连续同态。存在唯一的同态 $\widetilde{\varphi}$（从 $\widetilde{\mathrm{G}}$ 到 K 中的），它延拓 $\varphi$。

**c)** 设 $f \in \mathcal{C}_b(\mathrm{G})$。下列条件等价：

**(i)** 存在函数 $\widetilde{f} \in \mathcal{C}(\widetilde{\mathrm{G}})$，它延拓 $f$；

**(ii)** 函数 $f$ 属于 $\mathcal{C}(\mathrm{G})$ 中子空间（$\mathcal{C}(\mathrm{G})$ 中由特征标 $\chi\in\widehat{\mathrm{G}}$ 生成的）的闭包；

**(iii)** 由 $\gamma(x)f$（对 $x\in G$）组成的集在 $\mathcal{C}(G)$ 中是预紧的。

（为验证 (iii) 蕴涵 (i)，证明 $f$ 是一致连续的。然后考察诸 $\pmb{\gamma}(x)f$ 的闭包；这是一个紧度量空间 K。证明 $\varrho \colon x \mapsto \pmb{\gamma}(x)$ 是 G 到 K 的等距同构群中的一个连续同态；然后应用问题 $b)$ 把 $\varrho$ 延拓为 $\widetilde{\varrho}$，并置 $\widetilde{f}(x) = (\widetilde{\varrho}(x)f)(e).$）

我们称满足这些等价条件的函数 $f \in \mathcal{C}_b(\mathrm{G})$ 是概周期的。

**d)** 设 f 是 G 上的一个概周期函数。对每个 $\varepsilon > 0$ 以及 G 的每个紧子集 F，存在 $x \in G - F$ 使得 $\|\boldsymbol{\gamma}(x)f - f\| \leqslant \varepsilon$。

**e)** G 上的概周期函数所成的集是 $\mathcal{C}_{b}(\mathrm{G})$ 的一个星子代数。

## 解答

写 $\iota:G\to\widetilde G$ 为求值映射。以下闭包及预紧性对有界函数均取一致范数。

**(a)** 对每个 $\chi\in\widehat G$，坐标 $x\mapsto\chi(x)$ 连续，故 $\iota$ 对 $\widehat G_d$ 的对偶拓扑连续。由 Pontryagin 对偶性，特征标分离 $G$ 的点，故 $\iota$ 单射。若像的闭包是真子群，则紧交换商群有非平凡特征标。这给出 $\widetilde G$ 的一个非平凡特征标在 $\iota(G)$ 上恒为一。每个这样的特征标都来自 $\widehat G_d$ 的某个 $\chi$，其在 $\iota(G)$ 上的值为 $\chi(x)$，矛盾。

**(b)** 令 $L=\overline{\varphi(G)}\subset K$，它是紧交换子群，因为 $\varphi(G)$ 交换。拉回定义群同态 $\widehat L\to\widehat G_d$，$\alpha\mapsto\alpha\circ\varphi$，离散域保证其连续。取对偶得到连续同态 $\widetilde G\to L$，对 $\iota(x)$ 的像是 $\varphi(x)$，再包含入 $K$ 即为所求。唯一性在连续同态意义下由稠密性给出。

**(c)** 特征标在 $\widetilde G$ 上分离点且与共轭封闭。由 Stone–Weierstrass，有限线性组合一致稠密于 $C(\widetilde G)$。沿稠密 $\iota(G)$ 限制是等距映射，故其像为闭子空间，且恰是有限线性组合在 $G$ 上的一致闭包，即 (i) 与 (ii) 等价。

每个由 (i) 得到的 $f$ 的平移族包含在紧集 $\{x\mapsto \widetilde f(x+y):y\in\widetilde G\}$ 的像内，因为连续函数在紧群上的平移对一致范数连续，故 (iii) 成立。

现设 (iii)，用 $T_xh(t)=h(t+x)$ 记平移。轨道有有限一致范数网，由有限个连续函数在 $e$ 的连续性，$\sup_x|T_xf(y)-T_xf(e)|\to0$ 当 $y\to e$，因而 $f$ 一致连续。设 $M=\overline{\{T_xf\}}$。$T_x$ 在 $M$ 上为满射等距同构，且
$$
\sup_{u\in M}\|T_xu-u\|_\infty=\|T_xf-f\|_\infty\longrightarrow0\qquad(x\to e),
$$
因为在轨道上等式来自平移交换和等距，随后取闭包。紧度量空间 $M$ 的满射等距群在一致拓扑下紧，由 Arzelà–Ascoli 及满射等距映射在一致极限下仍为满射等距可知。这就得到连续同态 $\varrho:G\to\operatorname{Isom}(M)$，由 (b) 延拓为 $\widetilde\varrho$。令 $\widetilde f(y)=(\widetilde\varrho(y)f)(e)$，给出 (i)。

**(d)** 由 $\widetilde f$ 的一致连续性，取 $\widetilde G$ 中单位元开邻域 $U$，使 $\iota(x)\in U$ 就有 $\|T_xf-f\|_\infty<\varepsilon$。由 $\iota(G)$ 稠密，$\widetilde G$ 被 $U$ 的 $\iota(G)$ 平移覆盖，可取有限子覆盖。若 $\iota^{-1}(U)$ 包含于紧集 $F$，则 $G$ 是有限个 $F$ 的平移之并，因而紧，矛盾。因此存在 $\iota^{-1}(U)$ 中的 $x\notin F$，满足所求。

**(e)** 由 (i)，这些函数是限制映射 $C(\widetilde G)\to C_b(G)$ 的像，故在加法、乘法、标量乘法与逐点共轭下封闭。

---
