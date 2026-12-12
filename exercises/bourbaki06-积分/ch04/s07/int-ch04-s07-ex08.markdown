## 题面

一般记号与假设同习题 6，令 $S = \check{S}_{\mathcal{H}}(X)$ 。称函数 $f \in \mathcal{C}(S; \mathbf{R})$ 为 $\mathcal{H}$ -预解的，如果存在函数 $g \in \mathcal{H}^c$ 使 $f = g|S$ （此函数届时是唯一的）。

**a)** 试证：关于函数 $f \in \mathcal{C}(\mathbf{S};\mathbf{R})$ 的下列条件等价：

**(i)** $f$ 是 $\mathcal{H}$ -预解的。

**(ii)** 对每个 $x \in X$ ，$\underline{\mathrm{H}}_x^{\mathrm{S}}(f) = \overline{\mathrm{H}}_x^{\mathrm{S}}(f)$ 。

**(iii)** 对每个 $x \in X$ 及每对测度 $\mu_1, \mu_2$ （属于 $\mathcal{M}_x^S$ ），有 $\int f d\mu_1 = \int f d\mu_2$ 。

（利用习题 6 b) 与 c)。）

**b)** 试证下列性质等价：

**(i)** 每个函数 $f \in \mathcal{C}(\mathrm{S};\mathbf{R})$ 都是 $\mathcal{H}$ -预解的。

**(ii)** 对每个 $x \in X$ 及每个函数 $f \in \mathcal{C}(\mathrm{S};\mathbf{R})$ ，$\underline{\mathrm{H}}_x^{\mathrm{S}}(f) = \overline{\mathrm{H}}_x^{\mathrm{S}}(f)$ 。

**(iii)** 集 $\mathcal{M}_x^{\mathrm{S}}$ 化为单独一个元素。

**(iv)** 集 $\mathcal{H}^{\tilde{c}}$ 是格序的。

**(v)** 对每个函数 $u \in \mathcal{E}_{\mathcal{H}}$ （习题 6 g)），存在最大下界 $h_u$ （即 $u$ 在 $\mathcal{H}^c$ 中的最大下界）。

（为证 (iv) 蕴含 (i)，对 $\mathcal{H}^c$ 应用习题 7 d)，证明对每个点 $s \in S$ ，线性形式 $h \mapsto h(s)$ 在 $\mathcal{H}^c$ 中是格的；然后利用 Stone 定理及习题 6 c)。为证 (i) 蕴含 (v)，注意 $\mathcal{H}^c \subset \mathcal{E}_{\mathcal{H}}$ ，并考虑唯一的函数 $h_u \in \mathcal{H}^c$ ，它使 $h_u|S = u|S$ 。为证 (v) 蕴含 (iv)，注意若 $h \in \mathcal{H}^c$ 则 $-h^{-} = \inf(h,0) \in \mathcal{E}_{\mathcal{H}}$ ，并对 $u = -h^{-}$ 应用 (v)。）

**c)** 若 $b$ ) 的条件满足且 $\gamma_x$ 是 $\mathcal{M}_x^S$ 的唯一元素，试证映射 $x \mapsto \gamma_x$ （$X$ 到 $\mathcal{M}_+(X)$ 中，赋以淡拓扑）连续；由此推出此时有 $\mathrm{Ch}_{\mathcal{H}}(X) = \check{\mathrm{S}}_{\mathcal{H}}(X)$ （注意 $\gamma_x = \varepsilon_x$ 在 $\mathrm{Ch}_{\mathcal{H}}(X)$ 中成立）。

**d)** 为使每个函数 $f \in \mathcal{C}(\mathrm{S};\mathbf{R})$ 都是在 $S$ 上的限制（某个函数 $h \in \mathcal{H}$ 的限制），必须且只须 $\mathcal{H}$ 在 $\mathcal{C}(\mathrm{X};\mathbf{R})$ 中是闭的且是格序的。

## 解答

**a)** 由习题 6(b)，$\{\mu(f):\mu\in\mathcal M_x^S\}$ 是以两个包络为端点的闭区间，所以 (ii) 等价于 (iii)。若 $f=g|S$ 且 $g$ 调和，则该区间退化为 $g(x)$，故 (i) 蕴含 (ii)。反之令 $g(x)$ 为两个包络的公共值。上包络的定义是连续函数的下包络，所以 $g$ 上半连续；下包络给出下半连续，所以 $g$ 连续。对 $s\in S$，可用 $\varepsilon_s$ 表示 $s$，故 $g(s)=f(s)$。对每个 $x$ 及任一 $\mu\in\mathcal M_x^S$，有 $\mu(g)=\mu(f)=g(x)$，由习题 6(c) 得 $g$ 调和。该解的唯一性也由该题的限制等距性给出。

**b)** (i) 与 (ii) 由 a) 等价，且由连续函数分离 Radon 测度与 $\mathcal M_x^S$ 的非空性，(iii) 等价于对所有 $x,f$ 的 (iii) 条件，也即 (i)。若 $\mathcal H^c$ 格序，则由习题 6(c) 两者有相同的 $S$，再由习题 7(d)，每个 $s\in S$ 的点评价在 $\mathcal H^c$ 中都是格同态。因此 $\mathcal H^c|S$ 是含常数且分点的逐点子格，又为闭子空间，故由格型 Stone–Weierstrass 定理它等于 $C(S)$，即 (iv) 蕴含 (i)。

若 (i) 成立，对 $u\in\mathcal E_{\mathcal H}$，令 $h_u$ 为 $u|S$ 的调和延拓。对每个 $x$ 取 $\mu\in\mathcal M_x^S$，由习题 6(g)，$h_u(x)=\mu(u)\le u(x)$。若 $h\le u$ 且 $h$ 调和，则 $h|S\le h_u|S$，由调和空间的限制反映次序得到 $h\le h_u$，故 (v)。若 (v) 成立，对任意 $h,k\in\mathcal H^c$，函数 $\min(h,k)$ 属于 $\mathcal E_{\mathcal H}$，其在 $\mathcal H^c$ 中的最大下界正是 $h,k$ 的格下确界。再取负值即可得到上确界，故 (iv)。

**c)** 若 $x_i\to x$，由支于 $S$ 的概率测度空间的淡紧性，$\gamma_{x_i}$ 的每个淡聚点 $\rho$ 都是支于 $S$ 的概率测度。对每个 $h\in\mathcal H$，由连续性有 $\rho(h)=h(x)$，故 $\rho=\gamma_x$。因聚点唯一，网收敛，得到连续性。于是 $\{x:\gamma_x=\varepsilon_x\}$ 为闭集，由习题 6 的题首断言它恰为 $\operatorname{Ch}_{\mathcal H}(X)$，从而等于其闭包 $S$。

**d)** 若每个 $f\in C(S)$ 都来自 $\mathcal H$，则限制给出等距保序且反映次序的同构 $\mathcal H\simeq C(S)$，所以 $\mathcal H$ 完备，因而在 $C(X)$ 中闭，并且格序。反之若它闭而格序，习题 7(d) 令其在 $S$ 上的像为逐点子格，格型 Stone–Weierstrass 定理使像稠密，等距性和完备性使像闭，故像就是 $C(S)$。

---
