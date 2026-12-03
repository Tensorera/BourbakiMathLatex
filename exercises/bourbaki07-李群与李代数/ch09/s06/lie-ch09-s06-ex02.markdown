## 题面

**第 2 题** ¶

设 V 是 R 上的一个有限维实希尔伯特空间。给 V 上的多项式空间 $\mathbf{S}(\mathrm{V}^{*})$ 赋以《拓扑向量空间》第 V 章，§3，节 3，公式 (13) 与 (14) 所定义的内积（参见~习题 1）。用 $\gamma$ 表示 V 上的典则高斯测度（《积分》第 IX 章，§6，节 4 至 6）；于是，若 $(x_{i})_{1\leq i\leq n}$ 是 $V^{*}$ 的一个标准正交基，则有 $d\gamma(x)=(2\pi)^{-n/2}e^{-(x|x)/2}dx_{1}\ldots dx_{n}$。

**a)** 设 $q$ 是 $\mathbf{S}^2(\mathrm{V})$ 中定义 $\mathrm{V}^*$ 上内积的元素，并设 $\Delta: \mathbf{S}(\mathrm{V}^*) \to \mathbf{S}(\mathrm{V}^*)$ 是由与 $q$ 作内积所给出的算子（《代数》第 III 章，§11，节 9）。证明对每个标准正交基 $(x_i)_{1 \leq i \leq n}$（$\mathrm{V}^*$ 的）以及每个多项式 $\mathrm{P} \in \mathbf{S}(\mathrm{V}^*)$，有 $\Delta(\mathrm{P}) = \frac{1}{2} \sum_{i=1}^{n} \frac{\partial^2\mathrm{P}}{\partial x_i^2}$。b) 对 $\mathrm{P} \in \mathbf{S}(\mathrm{V}^*)$，置 $\mathrm{P}^* = \mathrm{P} * \gamma$，使得 $\mathrm{P}^*(x) = \int_{\mathrm{V}} \mathrm{P}(x - y) d\gamma(y)$（对 $x \in \mathrm{V}$）。证明等式 $\mathrm{P}^* = \sum_{n=1}^{\infty} \frac{\Delta^n(\mathrm{P})}{n!} = e^{\Delta}(\mathrm{P})$。

（化归为对函数 $x \mapsto e^{i(x|u)}$（$u \in \mathrm{V}$）证明类似的公式。）

**c)** 证明公式 $\int\overline{\mathrm{P}^{*}(ix)}\mathrm{Q}^{*}(ix)d\gamma(x)=(\mathrm{P}|\mathrm{Q})$（对 $\mathbf{S}(\mathrm{V}^{*})$ 中的 P 与 Q，后者等同于 $\mathbf{S}_{\mathbf{C}}((\mathrm{V}\otimes\mathbf{C})^{*})$ 的一个子空间）。

$d)$ 若 $\mathrm{P}$ 是 $\mathrm{V}$ 上的一个齐次多项式且 $\Delta (\mathrm{P}) = 0$，则 $\int_{\mathrm{V}}\mathrm{P}(x)^2 d\gamma (x) = (\mathrm{P}|\mathrm{P})$。

**e)** 设 W 是 V 的一个由反射生成的有限自同构群；用 H 表示 W 中反射组成的集合。对 $h \in H$，设 $e_{h} \in V$ 与 $f_{h} \in V^{*}$ 满足 $h(x) = x + f_{h}(x)e_{h}$。证明多项式 $P = \prod_{h \in H} f_{h}$ 满足 $\Delta(P) = 0$（利用第 V 章，§5，节 4，命题 5）。

## 解答

---
