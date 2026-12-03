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

对每个紧交换群 H，我们用 $\mu_{H}$ 表示 H 上的规范化 Haar 测度。

假设 G 是紧的。我们用 $E_{G}$ 表示 G 上由这样的复测度 $\mu$ 组成的集：$\mu$ 的 Fourier 变换取整数值。它是 $\mathcal{M}^{1}(G)$ 的一个交换子群，且包含 Haar 测度 $\mu_{G}$。我们用 $F_{G}$ 表示 $E_{G}$ 的由诸测度 $\widehat{x} i_{\mathrm{H}}(\mu_{\mathrm{H}})$ 生成的子群，其中 H 取遍 G 的闭子群（$i_{H}$ 表示 H 到 G 中的典范包含），而 $\widehat{x}$ 取遍 $\widehat{G}$。

这个习题的目标是证明 $E_{G} = F_{G}$（Cohen 幂等元定理）。

**a)** 设 $\varphi\colon\mathrm{G}_{1}\to\mathrm{G}_{2}$ 是紧交换群的一个态射。映射 $\mu\mapsto\varphi(\mu)$ 是从 $\mathrm{E}_{\mathrm{G}_{1}}$ 到 $\mathrm{E}_{\mathrm{G}_{2}}$ 中的一个群同态。

**b)** 对每个 $\mu \in \mathrm{E}_{\mathrm{G}}$ 与每个 $\widehat{x} \in \widehat{\mathrm{G}}$，有 $\widehat{x}\mu_{\mathrm{G}} \in \mathrm{E}_{\mathrm{G}}$。

设 $\mu$ 是 G 上的一个复测度。我们用 $\theta$ 表示 G 上满足 $\mu = \theta |\mu|$ 的函数。用 $\mathrm{A}_{\mu} \subset \mathcal{M}^{1}(\mathrm{G})$ 表示形如 $\widehat{x}\mu$ 的测度所成的集。设 $\nu$ 是 $\mathrm{A}_{\mu}$ 在 $\mathcal{M}^{1}(\mathrm{G})$ 中的一个附着点。

**c)** 若 $\nu$ 不属于 $\mathrm{A}_{\mu}$，则 $\nu$ 关于 $\mu_{\mathrm{G}}$ 是奇异的。

**d)** 设 $\varepsilon > 0$。设 $f \in \mathcal{C}(\mathrm{G})$ 是范数 $\leqslant 1$ 且满足 $\nu(f) > (1 - \varepsilon)\|\mu\|$ 的函数，并设 $\widehat{x} \in \widehat{\mathrm{G}}$ 满足 $\mathcal{R}(\mu(\widehat{x} f)) > (1 - \varepsilon)\|\mu\|$。证明

$$
\int_ {\mathrm{G}} | 1 - f \widehat {x} \theta | d | \mu | \leqslant 3 \varepsilon^ {1 / 2} \| \mu \|.
$$

**e)** 假设 $\mu \in \mathrm{E}_{\mathrm{G}}$。证明 $\| \nu \| \leqslant \| \mu \| - 1 / (36 \| \mu \|)$。（把前一问题应用于两个特征标 $\widehat{x}_1$ 与 $\widehat{x}_2$（满足 $\widehat{x}_1 \mu \neq \widehat{x}_2 \mu$），并注意 $\| \widehat{x}_1 \mu - \widehat{x}_2 \mu \| \geqslant 1$。）

**f)** 由此得出 $E_{G} = F_{G}$，且更精确地，每个测度 $\mu$（$E_{G}$ 中的）都可写成

$$
\mu = \sum_ {k \in \mathrm{K}} n _ {k} \widehat {x} _ {k} i (\mu_ {\mathrm{H} _ {k}})
$$

其中集合 K 是有限的，$n_{k} \in Z$，$\widehat{x}_{k} \in \widehat{G}$，且诸测度 $i(\mu_{\mathrm{H}_{k}})$ 两两不相交。（设 $\mu \in E_{G}$；证明存在测度 $\nu \neq 0$（在 $\{\nu \in A_{\mu} \mid \nu(G) \neq 0\}$ 的闭包中且范数最小）；然后利用 e) 证明 $\{\widehat{x} \in \widehat{G} \mid \nu(\widehat{x}) \neq 0\}$ 是有限集，并应用前一习题。）

## 解答

**a)** $\widehat{\varphi_*\mu}(\gamma)=\widehat\mu(\gamma\circ\varphi)$。线性和整数性都得到保持。

**b)** $\widehat{\gamma\mu_G}=\mathbf1_{\{\gamma\}}$。更一般，$\gamma i_H(\mu_H)$ 的变换是陪集 $\gamma H^\perp$ 的指标，因此 $F_G\subset E_G$。

**c)** 附着用 $C(G)^*$ 的弱星拓扑。若 $\nu\notin A_\mu$，取一网 $\gamma_i\mu\to\nu$。它的特征标逃离 $\widehat G$ 的每个有限集。写 $\mu=f\mu_G+\mu_s$。Riemann–Lebesgue 给 $\gamma_if\mu_G\to0$ 弱星，而任意弱星极限 $\nu$ 仍满足 $|\nu|\le|\mu_s|$，故奇异。最后的支配由对每个测试函数的估计 $|\int g\,d\nu|\le\int|g|\,d|\mu_s|$ 得到。

**d)** 对 $w=f\gamma\theta$ 有 $|w|\le1$ 和 $|1-w|^2\le2(1-\Re w)$。积分后 Cauchy–Schwarz 给 $\int|1-w|\,d|\mu|\le\sqrt{2\varepsilon}\|\mu\|$，从而得题面估计。

**e)** 这里须保留 $\nu\notin A_\mu$，且假定 $\mu\ne0$，否则原不等式不成立或没有定义。若 $\|\nu\|>(1-\varepsilon)\|\mu\|$，可取 $f$ 符合 d)；弱星极限且 $\nu$ 不在轨道保证至少两个不同的轨道元素满足 d)。由于 $|\gamma_j|=1$，逐点有 $|\gamma_j-\overline{f\theta}|=|1-f\theta\gamma_j|$，故由 d) 及三角不等式，
$$
1\le\|(\gamma_1-\gamma_2)\mu\|\le6\sqrt\varepsilon\|\mu\|.
$$
开头的下界来自两个不同整数 Fourier 变换至少有一处差的模 $\ge1$。令 $\varepsilon$ 从上趋向 $1-\|\nu\|/\|\mu\|$。

**f)** 设 $\mu\ne0$，令 $K$ 为 $A_\mu$ 的弱星闭包，紧且调制不变。$E_G$ 弱星闭。集合 $K\cap\{\nu:|\nu(G)|\ge1\}$ 非空且紧，取其中范数最小的 $\nu$。若 $A_\nu$ 内质量非零的不同元素无限多，取其中一个非轨道式的聚点来应用 e)，解释如下。这个无限集有一个聚点 $\eta$，仍有 $|\eta(G)|\ge1$；若 $\eta$ 本身也在轨道内，其邻域中亦有两个不同轨道元素，e) 的范数下降证明原封适用。于是 $\eta\in K$ 且 $\|\eta\|<\|\nu\|$，矛盾。由习题 25 c)，$\nu$ 是某紧子群 $H$ 的 Haar 测度乘非零三角多项式。

取 $\gamma_i\mu\to\nu$。由于 $|\gamma_i|=1$，此收敛也可用每个 $L^1(|\mu|)$ 密度作测试，由 $C(G)$ 的稠密性得到。把 $\mu$ 按 $H$ 的 Haar 测度分解成绝对连续部分与奇异部分，则对应的绝对连续部分也如此收敛到 $\nu$，因为 $\nu\ll i_H(\mu_H)$。若 $\gamma_i|H$ 逃离 $\widehat H$ 的有限集，绝对连续部分由 Riemann–Lebesgue 收敛到零。故某个限制值在子网中恒定，由某 $\gamma$ 代表，于是 $\nu=\gamma(\mu|_H)$。因此 $\mu|_H$ 在 $E_G$ 中且是 $H$ 上三角多项式乘 Haar；其 Fourier 系数为整数，诸 $H$ 上特征标皆可延到 $G$。减去 $\mu|_H$，总变差下降至少 $1$。有限次剥除证明 $E_G\subset F_G$。

最后可使不同子群的 Haar 测度互相奇异。两紧子群 Haar 测度非互相奇异，当且仅当交在二者中都是有限指数。先把有限分解按此等价关系分组，每组用各子群的和 $H$ 统一表示，其 Fourier 变换是 $\widehat G$ 中有限个 $H^\perp$ 陪集的线性组合，系数起初可为分数。选一组，使其对偶子群 $D=H^\perp$ 在「$[D:D\cap D']<\infty$」的偏序中极大（在交换律下取等价类）。此组的每个陪集可避开其他组的全部陪集，因为后者在该陪集中的交来自有限个无限指数子群。有限个无限指数子群的陪集不能覆盖群：从各子群的不同陪集取任意多代表，在这些有限均匀分布的卷积下，每个指定陪集的质量至多代表数的倒数，令代表数大于所给陪集数即可。故该组的每个 Fourier 系数等于某处原变换值，必为整数。逐组减去即得所需。这里互相奇异的是不同 $H$ 的 Haar 测度，同一 $H$ 上若有多个特征标项应合为一个多项式。若字面要求每一单项下的 Haar 都互相奇异，有限循环素数阶群上取 $\mu_G+\gamma\mu_G$ 即为反例（其在两个不同特征标处系数 $1$，其余为 $0$，只须素数阶 $\ge3$）。

---
