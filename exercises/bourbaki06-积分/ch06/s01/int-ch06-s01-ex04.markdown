## 题面

设 $\mathrm{T}, \mathrm{X}, \mathrm{Y}$ 是三个局部紧空间，其中 $\mathrm{X}$ 是无穷远处可数的。设 $\mu$ 是 $\mathrm{T}$ 上的正测度，$(\lambda_t)_{t \in \mathrm{T}}$ 是一个 $\mu$-适宜正测度族（在 $\mathrm{X}$ 上），且 $\nu = \int \lambda_t d\mu(t)$。假设下列两个条件之一成立：

**a)** Y 具有可数基；

**b)** 测度 $\nu$ 是有界的。

在这些条件下，若 $\pi$ 是 X 到 Y 中的 $\nu$-逆紧映射，则诸 $t \in \mathbf{T}$ 中使 $\pi$ 不是 $\lambda_t$-逆紧者所成之集是局部 $\mu$-可忽略的；此外，Y 上的正测度族 $(\pi(\lambda_t))_{t \in \mathbf{T}}$（在 T 中局部几乎处处有定义）是 $\mu$-适宜的，且

$$
\pi \left(\int \lambda_ {t} d \mu (t)\right) = \int \pi (\lambda_ {t}) d \mu (t).
$$

（在情形 $a$，对 $\rho_x = \varepsilon_{\pi(x)}$ 应用习题 2。在情形 $b$，注意 $\lambda_t$ 局部几乎处处有界，于是可归结为证明映射 $t \mapsto \pi(\lambda_t)$ 是淡 $\mu$-可测的（参见第 V 章 §3 第 2 号命题 4）。给定一个数 $\varepsilon > 0$，并设 $K$ 是 $T$ 的紧子集，首先注意 $X$ 中存在递增的紧集序列 $(F_m)$，使 $\pi$ 在每个 $F_m$ 上的限制连续，且令 $N_m = X - F_m$ 时有 $\nu(N_m) \leqslant \varepsilon/4^m$。设 $A_m$ 是 $t \in K$ 中使 $N_m$ 不是 $\lambda_t$-可积或使 $\lambda_t(N_m) > 1/2^m$ 的那些 t 所成的集；若 $A$ 是诸 $A_m$ 之并，则 $\mu(A) \leqslant \varepsilon/2$。设 $K_1$ 是 $K - A$ 的紧子集，使 $\mu(K - K_1) \leqslant \varepsilon$，且对每个函数 $g \in \mathcal{H}(X)$，$t \mapsto \int g(x) d\lambda_t(x)$ 在 $K_1$ 上的限制连续。利用 Urysohn 定理，试证对每个函数 $f \in \mathcal{H}(Y)$，在 $K_1$ 上 $t \mapsto \int f(\pi(x)) d\lambda_t(x)$ 的限制是连续函数的一致极限。）

## 解答

**a)** 对 $\rho_x=\varepsilon_{\pi(x)}$ 应用习题 2。Dirac 映射是从 $Y$ 到正测度淡空间的拓扑嵌入：测试函数连续，并且每个点的邻域内可选一个在该点取值 $1$ 的紧支集截断。故 $\rho_x$ 的所得 $\lambda_t$-淡可测性等价于 $\pi$ 的 $\lambda_t$-可测性。其适宜性的标量条件正是 $g\circ\pi$ 对每个 $g\in\mathcal K(Y)$ 本质可积，即 $\lambda_t$-逆紧的其余条件。内层积分是像测度，习题 2 即给出所求结论。

**b)** 非负迭代积分公式说明 $\lambda_t(X)<\infty$ 局部几乎处处。对任意小的 $\varepsilon>0$，由 $\pi$ 的 Lusin 性与 $X$ 的可数紧集覆盖，取递增紧集 $F_m$，其上 $\pi$ 连续且 $\nu(X\setminus F_m)\le\varepsilon/(2\cdot 4^m)$；有限并不破坏这些连续性。$X\setminus\bigcup_m F_m$ 为 $\nu$-零集，因而也是局部几乎所有 $t$ 的 $\lambda_t$-零集。$\lambda_t$ 有限时，这就使 $\pi$ 为 $\lambda_t$-可测且逆紧。

固定 $K\subset T$ 紧。迭代公式及 Markov 不等式表明，在 $K$ 中违反 $\lambda_t(X\setminus F_m)\le2^{-m}$ 的点（连同不可积的例外）的并集测度至多 $\varepsilon/2$。取其补集中的紧集 $K_1$，使 $\mu(K\setminus K_1)\le\varepsilon$，并使 $t\mapsto\lambda_t$ 在 $K_1$ 淡连续；这是内正则性和 Lusin 性的直接应用。给定 $g\in\mathcal K(Y)$，由 Tietze 延拓及紧支集截断，取 $a_m\in\mathcal K(X)$，在 $F_m$ 等于 $g\circ\pi$ 且一致有界。于是
$$
|\pi(\lambda_t)(g)-\lambda_t(a_m)|\le C_g2^{-m}\qquad(t\in K_1).
$$
故每项测试在 $K_1$ 连续，像测度族淡可测。最后对 $g\circ\pi$ 运用标量迭代积分公式，得到适宜性及所求恒等式。

---
