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

设 $\mu$ 为 $\mathbf{T}$ 上的一个测度。

**a)** 对每个 $x \in \mathbf{T}$，有

$$
\mu (\{x \}) = \lim _ {\mathrm{H} \rightarrow + \infty} \frac {1}{2 \mathrm{H} + 1} \sum_ {| h | \leqslant \mathrm{H}} \widehat {\mu} (h) e ^ {2 i \pi h x}.
$$

**b)** 我们置 $\mu = \mu_d + \mu_a$，其中 $\mu_a$ 是原子测度，$\mu_d$ 是弥散测度（INT，V，§5，第 10 节，命题 15）。设 S 为 $\mu_a$ 的支集。我们有

$$
\lim _ {\mathrm{H} \to + \infty} \frac {1}{2 \mathrm{H} + 1} \sum_ {| h | \leqslant \mathrm{H}} | \widehat {\mu} (h) | ^ {2} = \sum_ {x \in \mathrm{S}} | \mu (\{s \}) | ^ {2}
$$

（考察 $(\mu * \widetilde{\mu})(\{0\})$）。

**c)** 设 $\mu$ 为 $\mathbf{T}$ 上的一个概率测度。下列条件等价：

**(i)** 存在 $x \in \mathbf{T}$ 使得 $\mu = \varepsilon_x$；

**(ii)** 我们有 $\lim_{|h|\to+\infty}|\widehat{\mu}(h)|^{2}=1$；

**(iii)** 我们有

$$
\lim _ {\mathrm{H} \rightarrow + \infty} \frac {1}{2 \mathrm{H} + 1} \sum_ {| h | \leqslant \mathrm{H}} | \widehat {\mu} (h) | ^ {2} = 1.
$$

## 解答

**a)** 写 $B_H(t)=(2H+1)^{-1}\sum_{|h|\le H}e^{2\pi iht}$。有 $|B_H|\le1$、$B_H(0)=1$，且 $t\ne0$ 时由等比和知 $B_H(t)\to0$。所求平均值为 $\int B_H(x-y)\,d\mu(y)$，对全变差用支配收敛即得 $\mu(\{x\})$。

**b)** 置 $\widetilde\mu(B)=\overline{\mu(-B)}$，则 $\widehat{\mu*\widetilde\mu}(h)=|\widehat\mu(h)|^2$，且
$$
(\mu*\widetilde\mu)(\{0\})
=\int \mu(\{y\})\,d\overline{\mu}(y)
=\sum_{\mu(\{y\})\ne0}|\mu(\{y\})|^2.
$$
第一等式是对角线示性函数的 Fubini 公式；原子至多可数，将零项添入即可在题面的 $S$ 上求和。对 $\mu*\widetilde\mu$ 应用 a)。

**c)** (i) 给出全部 Fourier 系数的模均为 $1$，所以推出 (ii)，而 (ii) 由 Cesàro 平均推出 (iii)。若 (iii) 成立，记各原子质量为 $a_j\ge0$，则 $1=\sum_j a_j^2\le(\sum_j a_j)^2\le1$。第一处取等说明至多一个 $a_j$ 严格正，末处取等说明它的值为 $1$，即 (i)。

---
