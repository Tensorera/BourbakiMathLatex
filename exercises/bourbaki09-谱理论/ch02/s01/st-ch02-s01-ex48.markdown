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

**a)** 设 $p \in [1, +\infty[$。$L^p(\mathbf{R})$ 的子集 X 是相对紧的，当且仅当它有界并满足条件

$$
\lim _ {y \to 0} \sup _ {f \in X} \| \boldsymbol {\gamma} (y) f - f \| _ {p} = 0
$$

$$
\lim _ {\mathrm{R} \to + \infty} \sup _ {f \in \mathrm{X}} \| (1 - \varphi_ {\mathrm{R}}) f \| _ {p} = 0,
$$

其中 $\varphi_{R}$ 是区间 $[-R,R]$ 的特征函数（参看 INT，VIII，第 205 页，习题 26）。

**b)** 设 X 是 $\mathrm{L}^{2}(\mathbf{R})$ 的一个有界子集。证明 X 是预紧的，当且仅当

$$
\lim _ {\mathrm{R} \to + \infty} \sup _ {f \in \mathrm{X}} \int_ {\mathbf {R}} (1 - \varphi_ {\mathrm{R}}) (| f | ^ {2} + | \widehat {f} | ^ {2}) d x = 0.
$$

**c)** 设 $(f_{n})$ 是 $\mathrm{L}^{2}(\mathbf{R})$ 中的一个序列，在 $\mathrm{L}^{2}(\mathbf{R})$ 中规范正交，且使得 $\sup_{n}|f_{n}|$ 属于 $\mathrm{L}^{2}(\mathbf{R})$。则 $\sup_{n}|\widehat{f_{n}}|$ 不属于 $\mathrm{L}^{2}(\mathbf{R})$。

## 解答

**(a)** 必要性由有限 $\varepsilon$ 网得到：平移在 $L^p$ 中强连续且等距，截去 $[-R,R]$ 外的部分是范数不超过一的算子，并对每个固定函数强趋零。因此二者在相对紧集上一致满足题设。反之，取正光滑紧支集核 $\eta_\delta$，积分为一，支于 $[-\delta,\delta]$。题设的平移估计给
$$
\sup_{f\in X}\|\eta_\delta*f-f\|_p
\le\sup_{|y|\le\delta,\,f\in X}\|\gamma(y)f-f\|_p\longrightarrow0.
$$
再用一致尾估计，可把每个 $f$ 一致逼近到任意精度于 $1_{[-R,R]}(\eta_\delta*f)$。固定 $\delta,R$ 时，Hölder 不等式应用于 $\eta_\delta$ 与其导数，给卷积在 $[-R,R]$ 上的一致界与一致 Lipschitz 界。由 Arzelà–Ascoli，这些限制在一致范数（因而在 $L^p([-R,R])$）预紧，延零后也预紧。故原集全有界，在完备的 $L^p$ 中相对紧。

**(b)** 若 $X$ 相对紧，则其 Fourier 像由 Plancherel 也相对紧，对二者用 (a) 的尾条件。反之，Plancherel 给
$$
\|\gamma(y)f-f\|_2^2=\int|e^{-2\pi i y\xi}-1|^2\,|\widehat f(\xi)|^2\,d\xi.
$$
在固定有界频率区间上乘子一致趋零且 $\|f\|_2$ 有一致界，区间外用乘子上界 $2$ 与频率尾条件。于是 (a) 的两个条件都成立。

**(c)** 若两个逐点上确界都属于 $L^2$，其平方积分的尾控制两族的一致尾积分。由 (b)，$\{f_n\}$ 相对紧，但不同的正交归一向量之间距离 $\sqrt2$，矛盾。

---
