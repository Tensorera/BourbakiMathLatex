## 题面

在下面的习题中，当 E 是巴拿赫空间时，我们用 $\mathcal{C}alk(E)$ 表示卡尔金代数 $\mathcal{L}(E)/\mathcal{L}^{c}(E)$ 。用 $\pi$ 表示从 $\mathcal{L}(E)$ 到 $\mathcal{C}alk(E)$ 上的典范投影 。

若 E 是复希尔伯特空间，我们给 $\mathcal{C}alk(\mathrm{E})$ 赋以由 $\mathcal{L}(\mathrm{E})$ 的对合经取商而诱导的对合。

设 $\mathrm{E} = \ell^2 (\mathbf{N})$ ，$(e_n)$ 是 E 的典范基。我们定义 $u\in \mathcal{L}(\mathrm{E})$ 为满足 $u(e_i) = e_{i + 1}$ （$i\in \mathbf{N}$ ）的自同态。设 $\mathrm{F} = \mathrm{E}\oplus \mathrm{E}$ ，$v = u\oplus (u^{*} + 2\cdot 1_{\mathrm{E}})\in \mathcal{L}(\mathrm{F})$ 。设 $\overline{v} = \pi (v)$ 是 $v$ 在卡尔金代数 $\mathcal{Calk}(\mathrm{F})$ 中的像。

**a)** 自同态 $v$ 是指标为 -1 的弗雷德霍姆自同态，而 $v - 2 \cdot 1_{\mathrm{E}}$ 是指标为 1 的弗雷德霍姆自同态。

**b)** 设 $p = \mathrm{X}(\mathrm{X} - 2) \in \mathbf{C}[\mathrm{X}]$ ，S 是 $\overline{v}$ 的指数谱（I, p. 173 的习题 5）。我们有 $0 \in p(\mathrm{S})$ ，但 0 不属于 $p(\overline{v})$ 的指数谱。（利用习题 3。）

## 解答

**(a)** 单边移位 $u$ 单射、余核一维，而 $u^*$ 满射、核一维。又 $u^*+2I$ 与 $u-2I$ 都用 Neumann 级数可逆。因此 $v=u\oplus(u^*+2I)$ 和 $v-2I_F=(u-2I)\oplus u^*$ 都为 Fredholm，且指标相反。按照题面在本题采用的核减余核约定，两指标分别为 $-1,1$；按照 III.43 正文，则分别为 $1,-1$。

**(b)** 这里的“指数谱”是 I.173 定义的指数谱：$\lambda$ 属于该谱当且仅当 $a-\lambda I$ 不在可逆群的单位分量内。由第 3 题，Calkin 中的可逆元在单位分量内恰当其 Fredholm 指标为零。因 $v$ 与 $v-2I_F$ 的指标都非零，$0$ 与 $2$ 都属于 $S$，从而 $0=p(0)=p(2)\in p(S)$。但 $p(v)=v(v-2I_F)$ 是 Fredholm，两个指标相消，故其商像属于单位分量。即 $0$ 不在 $p(\bar v)$ 的指数谱中。

---
