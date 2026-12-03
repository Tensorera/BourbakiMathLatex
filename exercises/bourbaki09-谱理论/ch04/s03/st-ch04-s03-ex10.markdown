## 题面

设 $n \in \mathbf{N}$ ，$U$ 是 $\mathbf{R}^n$ 的开子集。设 $k \in \mathbf{N}$ 且 $p \in [1, +\infty[$。设 $V \subset U$ 是相对紧的开子集。

设 $\varphi \in \mathcal{D}(\mathbf{R}^n)$ 是正函数，其支撑含于 $\mathbf{R}^n$ 的单位球且积分为 1。对每个 $\varepsilon > 0$ 以及 $x \in \mathbf{R}^n$ ，我们令 $\varphi_{\varepsilon}(x) = \varepsilon^{-n}\varphi(x/\varepsilon)$。设 $f \in \mathrm{W}^{k,p}(\mathrm{U})$ 。

**a)** $f_{\mathrm{V}}$ （即 $f$ 到 V 的限制）属于 $\mathrm{W}^{k,p}(\mathrm{V})$ 。

**b)** 设 $\widetilde{f}$ 是 $\mathbf{R}^n$ 上在 U 上与 $f$ 一致且在 U 外为零的函数。当 $\varepsilon \to 0$ 时，$\widetilde{f} * \varphi_{\varepsilon}$ 到 V 的限制属于 $\mathrm{W}^{k,p}(\mathrm{V})$ 且收敛于 $f_{\mathrm{V}}$ 在 $\mathrm{W}^{k,p}(\mathrm{V})$ 中。

## 解答

**(a)** 对 $\phi\in\mathcal D(V)$，其在 $U$ 的零延拓仍是测试函数。故 $f_V$ 的弱导数正是 $(\partial^\alpha f)|_V$，都在 $L^p(V)$。

**(b)** 记 $g_\alpha=\partial^\alpha f$，把 $f$ 和每个 $g_\alpha$ 分别在 $U$ 外延拓为零。对 $\varepsilon<\operatorname{dist}(\overline V,\mathbb R^n\setminus U)$ 与 $x\in V$，函数 $y\mapsto\varphi_\varepsilon(x-y)$ 的支撑在 $U$ 内。对这一个测试函数用弱导数定义，其中 $x$ 与 $y$ 的导数互差一个负号，可得
$$
\partial^\alpha(\widetilde f*\varphi_\varepsilon)(x)
=(\widetilde g_\alpha*\varphi_\varepsilon)(x).
$$
全空间上 $L^p$ 函数的平移在 $1\le p<\infty$ 时范数连续，因此 $\|\widetilde g_\alpha*\varphi_\varepsilon-\widetilde g_\alpha\|_p\to0$，可由卷积是这些平移的加权平均直接估计。限制到 $V$ 后对 $|\alpha|\le k$ 求和，即得所需 Sobolev 范数收敛。对于任意 $\varepsilon>0$，卷积光滑且其各阶导数在全空间都属于 $L^p$（以 $\partial^\alpha\varphi_\varepsilon$ 的 $L^1$ 范数作卷积估计），所以限制确实属于 $W^{k,p}(V)$。

---
