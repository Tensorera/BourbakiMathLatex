## 题面

设 H 为空间 $\mathcal{L}^1 (\mathrm{T},\mu)$ 的一个有界子集，$\widetilde{\mathrm{H}}$ 为它在 Banach 空间 $\mathrm{L}^1 (\mathrm{T},\mu)$ 中的典范像。证明下列条件等价：

$\alpha)$ 下列两个条件成立：

$\alpha_{1})$ 对每个 $\varepsilon > 0$，存在紧集 $L \subset T$，使 $\int_{T - L} |f| d\mu \leqslant \varepsilon$ 对一切 $f \in H$ 成立；

$\alpha_{2})$ 对每个 $\varepsilon > 0$，存在 $\eta > 0$，使对 T 的每个满足 $\mu^{*}(\mathrm{U}) \leqslant \eta$ 的开集 U，有 $\int_{\mathrm{U}} |f| d\mu \leqslant \varepsilon$，对一切 $f \in \mathrm{H}$。

$\beta)$ 条件 $\alpha_{1}$ ) 与下列条件 $\beta_{2}$ ) 都成立：

$\beta_{2})$ 对每个紧集 $\mathbf{K} \subset \mathbf{T}$ 及每个 $\varepsilon > 0$，存在开邻域 $\mathbf{U}$（含 $\mathbf{K}$），使 $\int_{\mathbf{U} - \mathbf{K}} |f| d\mu \leqslant \varepsilon$ 对一切 $f \in \mathbf{H}$ 成立。

$\gamma)$ 对每个函数序列 $(g_n)$（属于 $\mathcal{L}^{\infty}$，一致有界且依测度收敛于一个函数 $g$），有 $\lim_{n\to \infty}\int fg_n d\mu = \int fg d\mu$，对 $f$ 跑遍 H 一致地成立。

$\delta)$ 对每个由 T 上连续且在无穷远点趋于 0 的函数组成的一致有界序列 $(h_n)$，若 $\lim_{n\to \infty}h_n(t) = 0$ 对每个 $t\in \mathbb{T}$ 成立，则 $\lim_{n\to \infty}\int fh_n d\mu = 0$ 对 $f$ 跑遍 H 一致地成立。

$\zeta)$ 对 T 的两两不相交开集的每个无穷序列 $(\mathbf{U}_n)$，有 $\lim_{n\to \infty}\int_{\mathbf{U}_n}f d\mu = 0$，对 $f$ 跑遍 H 一致地成立。

（为证 $\zeta$ ) 蕴含 $\beta$ ) 且 $\beta$ ) 蕴含 $\alpha$ )，按习题 13 $b$ ) 的方式使用“滑峰法”。然后证明 $\alpha$ ) 蕴含 $\gamma$ )，$\gamma$ 蕴含 $\delta$ )，以及 $\delta$ ) 蕴含 $\zeta$。）

若再假设：对每个 $t \in \mathbf{T}$（满足 $\mu(\{t\}) \neq 0$），$f(t)$ 所成的集在 $\mathbf{R}$ 中有界（当 $f$ 跑遍 $\mathbf{H}$），试证上述条件与下列条件等价：

$\theta)$ H 是 $\mathbf{L}^1$ 关于弱化拓扑 $\sigma (\mathbf{L}^{1},\mathbf{L}^{\infty})$ 的一个相对紧子集

（为证 $\theta$ ) 蕴含 $\beta$ )，用反证法，并利用 Šmulian 定理（TVS, IV, §5, No. 3, 定理 2）与“滑峰法”。为证 $\alpha$ ) 蕴含 $\theta$ )，先证 H 在 $\mathcal{L}^1$ 中有界，然后应用 Eberlein 定理（TVS, IV, §5, No. 3, 定理 1），并利用习题 14。）

## 解答

---
