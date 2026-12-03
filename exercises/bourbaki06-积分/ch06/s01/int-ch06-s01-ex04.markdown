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

---
