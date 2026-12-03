## 题面

设 E 是 Hausdorff 局部凸空间，X 是 E 中的紧凸集，P 是在 X 上连续且凸的有限数值函数所成的集；$\mu \prec \nu$ 表示由 P 在 $\mathcal{M}_{+}(X)$ 上定义的预序关系（习题 2）。

**a)** 试证 $\mu \prec \nu$ 是 $\mathcal{M}_{+}(\mathrm{X})$ 上的一个序关系（利用 TVS, II, §5 习题 29），并且，对每个 $x \in \mathrm{X}$ ，关系 $\varepsilon_x \prec \mu$ 等价于说 $\mu$ 的质量为 1 且 $x$ 是 $\mu$ 的重心。于是，对每个质量为 1 的（关于前述序关系的）极大测度 $\mu$ ，存在一个且仅一个 $x \in \mathrm{X}$ 使 $\varepsilon_x \prec \mu$ 。反之，每个 $z \in \mathrm{X}$ 都是至少一个极大测度的重心。为使 $x \in \mathrm{X}$ 是 $\mathrm{X}$ 的极值点，必须且只须 $\varepsilon_x$ 是极大测度。

**b)** 设 $\mu$ 是 $\mathrm{X}$ 上的极大测度，$f$ 是 $\mathcal{C}_{+}(\mathrm{X})$ 中的函数。试证：对每个 $\varepsilon > 0$ ，存在函数 $g$ 在 $\mathrm{X}$ 上连续且凸，使 $0 \leqslant g \leqslant f$ 且 $\mu(g) \geqslant \mu(f) - \varepsilon$ （利用习题 3 b) 与 2 d)）。由此推出 $\mu$ 的支集含于 $\mathrm{X}$ 的极值点所成之集的闭包中。

**c)** 设 $\mu$ 是 $X$ 上的极大测度，$(f_n)_{n \geqslant 1}$ 是 $\mathcal{C}_+(X)$ 中函数的递减序列。试证：若对每个极值点 $x \in X$ 序列 $(f_n(x))$ 趋于 0，则 $\lim_{n \to \infty} \mu(f_n) = 0$ （利用 $b$ ) 构造连续凸函数的递减序列 $(g_n)$ ，使 $0 \leqslant g_n \leqslant f_n$ 与 $\mu(g_n) \geqslant \mu(f_n) - \varepsilon$ 对一切 $n$ 成立，并证明序列 $(g_n(y))$ 对每个 $y \in X$ 趋于 0）。

**d)** 由 c) 推出：若 $A \subset X$ 不含任何极值点，且是 X 的紧子集序列 $(\mathrm{K}_{n})$ 之并，其中每个紧子集都是 X 中开集的可数交，则 $\mu(\mathrm{A}) = 0$ 对每个极大测度 $\mu$ 成立。

**e)** 设 $\mathcal{A}$ 是 X 上的连续函数所成的向量空间，这些函数是 E 上连续仿射线性函数在 X 上的限制。关系 $\lambda \prec \mu$ 蕴含等式 $\lambda(h) = \mu(h)$ 对每个函数 $h \in \mathcal{A}$ 成立；对每个函数 $f \in \mathcal{C}(\mathrm{X};\mathbf{R})$ ，$\mathrm{S}(f)$ （函数 $h \in \mathcal{A}$ 中满足 $f \leqslant h$ 者的下包络）也是函数 $g \in -\mathcal{P}$ 中满足 $f \leqslant g$ 者的下包络。对每个 $x \in X$ ，关系 $\varepsilon_x \prec \mu$ 等价于 $h(x) = \langle h, \mu \rangle$ 对一切 $h \in \mathcal{A}$ 成立；X 的极值点与 $\mathcal{A}$ -极值点相同。若 $f \in \mathcal{P}$ ，则对每个 $x \in X$ ，

$$
\mathrm{S} (f) (x) = \sup _ {\varepsilon_ {x} \prec \mu} \int f (y) d \mu (y)\tag{*}
$$

（利用习题 2 b)）。若只假定 f 在 X 上凸且上半连续，则此公式不一定再成立（用习题 1 b) 的记号，考虑在 I 在 K 中的像上等于 1、而在其余处等于 0 的函数 f）。

**f)** 试证：当把右端限于以 x 为重心的离散测度 $\mu$ 时，公式 (*) 仍然成立。

## 解答

---
