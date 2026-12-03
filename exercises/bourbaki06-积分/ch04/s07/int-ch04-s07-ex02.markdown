## 题面

设 X 是紧空间，P 是 X 上取值于 $]-\infty,+\infty]$ 的下半连续数值函数所成的集。假定 P 包含有限常数；对每个函数 $h\in P$ 及 X 上每个正测度 $\mu$ ，$\mu^{*}(h)$ 有定义且 $>-\infty$ （§4 习题 5）。

**a)** 对两个正测度 $\mu, \nu$ （$X$ 上的），把 $\mu \prec \nu$ 定义为：$\mu^{*}(h) \leqslant \nu^{*}(h)$ 对每个函数 $h \in \mathcal{P}$ 成立。试证关系 $\mu \prec \nu$ 是 $\mathcal{M}_{+}(X)$ 上的一个预序关系；它蕴涵 $\mu(1) = \nu(1)$ 、$c\mu \prec c\nu$ （对一切 $c > 0$ ），以及 $\mu + \lambda \prec \nu + \lambda$ 对每个测度 $\lambda \in \mathcal{M}_{+}(X)$ 成立。

**b)** 假定 $\mathcal{P} + \mathcal{P} \subset \mathcal{P}$ ，且 $c \cdot \mathcal{P} \subset \mathcal{P}$ 对 $c > 0$ 成立。设 $\mu$ 是 $X$ 上一个正测度，$f$ 是 $\mathcal{C}(X; \mathbf{R})$ 中一个函数。用 $Q_f$ 表示函数 $h \geqslant f$ （$\mathcal{P}$ 中的）所成的集，用 $M_\mu$ 表示测度 $\lambda \in \mathcal{M}_+(X)$ （满足 $\lambda \prec \mu$ 者）所成的集。试证

$$
\sup _ {\lambda \in \mathrm{M} _ {\mu}} \lambda (f) = \inf _ {h \in \mathrm{Q} _ {f}} \mu^ {*} (h).
$$

（对每个函数 $g \in \mathcal{C}(\mathrm{X};\mathbf{R})$ ，令 $p(g) = \inf_{h \in \mathrm{Q}_g} \mu^*(h)$ 。试证：$p(g + g') \leqslant p(g) + p(g')$ 与 $p(cg) = c \cdot p(g)$ 对 $g, g'$ （$\mathcal{C}(\mathrm{X};\mathbf{R})$ 中的）及 $c > 0$ 成立；另一方面证明 $\mathrm{M}_{\mu}$ 恰与满足下列条件的测度 $\lambda \in \mathcal{M}_{+}(\mathrm{X})$ 所成之集相同：对每个函数 $g \in \mathcal{C}(\mathrm{X};\mathbf{R})$ 有 $\lambda(g) \leqslant p(g)$ ，然后应用 Hahn-Banach 定理得出结论。）若 $\mathcal{P}$ 中函数连续且 $S_0(f)$ 是 $Q_f$ 的下包络，则也有 $\mu(S_0(f)) = \sup \lambda(f)$ 。

$$
\lambda \in \mathrm{M} _ {\mu}
$$

**c)** 若集 $\mathcal{P}_0$ （由 $\mathcal{P}$ 中在 X 上连续且有限的函数组成）在 $\mathcal{C}(\mathrm{X};\mathbf{R})$ 中完全，则关系 $\mu \prec \nu$ 是 $\mathcal{M}_{+}(\mathrm{X})$ 上的一个序关系。若测度 $\nu \in \mathcal{M}_{+}(\mathrm{X})$ 对此序关系是极大的，则每个测度 $\nu'$ （满足 $0 \leqslant \nu' \leqslant \nu$ 者，对通常的序）也是极大的（用反证法并利用 $a$ )）。若 $\mathcal{P}_0 = \mathcal{P}$ 且 $\mathcal{P}$ 完全，则关于序关系 $\mu \prec \nu$ 的每个递增有向集对此关系在 $\mathcal{M}_{+}(\mathrm{X})$ 中有上确界；特别地，$\mathcal{M}_{+}(\mathrm{X})$ 对此关系是归纳的。

**d)** 假定 $\mathcal{P}$ 中函数连续且有限，$\mathcal{P}$ 在 $\mathcal{C}(\mathrm{X};\mathbf{R})$ 中完全，且 $\mathcal{P} + \mathcal{P} \subset \mathcal{P}$ 与 $c \cdot \mathcal{P} \subset \mathcal{P}$ 对一切 $c > 0$ 成立。对每个函数 $f \in \mathcal{C}(\mathrm{X};\mathbf{R})$ ，用 $\mathrm{S}(f)$ 表示函数 $h \in -\mathcal{P}$ （满足 $f \leqslant h$ ）的下包络；对每个 $\varepsilon > 0$ ，用 $\mathrm{K}_{f,\varepsilon}$ 表示由 $x \in \mathrm{X}$ （使 $\mathrm{S}(f)(x) \geqslant f(x) + \varepsilon$ 者）组成的集。试证下列条件等价：

$\alpha)$ 测度 $\mu \in \mathcal{M}_{+}(\mathrm{X})$ 关于序关系 $\lambda \prec \lambda'$ 是极大的。

$\beta)$ 对每个函数 $f \in \mathcal{C}(\mathrm{X}; \mathbf{R})$ ，$\mu(\mathrm{S}(f)) = \mu(f)$ 。

$\beta^{\prime})$ 对每个函数 $f \in \mathcal{P}$ ，$\mu(\mathrm{S}(f)) = \mu(f)$ 。

$\gamma)$ 对每个函数 $f \in \mathcal{C}(\mathrm{X}; \mathbf{R})$ 及每个 $\varepsilon > 0$ ，$\mu(\mathrm{K}_{f,\varepsilon}) = 0$ 。

$\gamma^{\prime})$ 对每个函数 $f\in \mathcal{P}$ 及每个 $\varepsilon >0$ ，$\mu (\mathrm{K}_{f,\varepsilon}) = 0$

（把 b) 应用于 $-\mathcal{P}$ 。）

**e)** 在 $d$ ) 的假设下，试证：若 $\mu$ 与 $\mu'$ 是 $X$ 上对关系 $\prec$ 极大的两个正测度，则 $\mu + \mu'$ 亦然。由此推出：对此序关系极大的正测度所成之集对通常的序关系 $\leqslant$ 是一个格。

## 解答

---
