## 题面

记号与假设同上一习题。设 $(\mu_n)$ 是 $\mathcal{M}_+^b$ 中对距离 D 的一个 Cauchy 序列；证明序列 $(\mu_n)$ 是收敛的（这给出了空间 $\mathcal{M}_+^b$ 对紧拓扑是波兰空间这一事实的一个新证明）。可以按如下方式进行：

**a)** 设 $\varepsilon > 0$ 与 $a > 0$ 是两个实数；存在一个有限子集 $F$（$T$ 的），使得 $\sup_{n} \mu_n^\bullet(T - F^a) \leqslant \varepsilon$（选取一个整数 $N \geqslant 1$ 与一个紧子集 $K$（$T$ 的），使得 $\sup_{n \geqslant N} D(\mu_n, \mu_N) \leqslant \varepsilon/2$ 且 $\mu_N^\bullet(T - K) \leqslant \varepsilon/2$；由此推出 $\sup_{n \geqslant N} |\mu_n^\bullet(T) - \mu^\bullet(T)| \leqslant \varepsilon$ 与 $\sup_{n \geqslant N} \mu_n^\bullet(T - K^{a/2}) \leqslant \varepsilon$；最后选取一个有限子集 $F$（$T$ 的），使得 $K^{a/2} \subset F^a$ 且 $\sup_{n \geqslant N} \mu_n^\bullet(T - F^a) \leqslant \varepsilon$）。

**b)** 设 $\varepsilon > 0$；存在一个紧子集 $K$（$T$ 的），使得 $\sup_{n} \mu_n^\bullet(T - K) \leqslant \varepsilon$（对每个整数 $p \geqslant 1$，选取一个有限子集 $F_p$（$T$ 的），使得 $\mu_n^\bullet(T - (F_p)^{2^{-p}}) \leqslant \varepsilon / 2^p$，并置 $K = \bigcap_{p\geqslant 1}(\overline{(F_p)^{2^{-p}}})$。

**c)** 由 $b$ ) 推出，Cauchy 序列 $(\mu_n)$ 有一个收敛的子序列（对距离 D）。

## 解答

**a)** 由 Cauchy 条件取 $N$ 使对 $n\ge N$ 有 $D(\mu_n,\mu_N)<\min(a/2,\varepsilon/2)$，并取紧集 $K$ 满足 $\mu_N(T\setminus K)<\varepsilon/2$。对闭集 $F=T\setminus K^{a/2}$ 取可用参数 $b<\min(a/2,\varepsilon/2)$；因 $F^b$ 不遇到 $K$，
\[
\mu_n(F)\le\mu_N(T\setminus K)+b<\varepsilon.
\]
用 $F=T$ 的距离不等式还得到 $\left|\mu_n(T)-\mu_N(T)\right|<\varepsilon$，题面此处的 $\mu$ 应为 $\mu_N$。在 $K$ 中取有限 $a/2$ 网 $F_0$，即 $K^{a/2}\subset F_0^a$。对前 $N-1$ 项，也以各自紧集控制质量，再给那些紧集取有限 $a$ 网，将所有网并入 $F_0$。所得有限 $F$ 满足题设。

**b)** 用 **a)** 选取给定的 $F_p$，令 $K=\bigcap_p\overline{F_p^{2^{-p}}}$。它闭且全有界：对每个 $p$，它包含于以 $F_p$ 为中心、半径 $2^{1-p}$ 的有限球并。由完备性 $K$ 紧。又
\[
\mu_n(T\setminus K)\le\sum_{p\ge1}\mu_n(T\setminus\overline{F_p^{2^{-p}}})\le\varepsilon,
\]
对全部 $n$ 成立。

**c)** 各测度总质量由 Cauchy 条件一致有界。**b)** 与 Prokhorov 定理给出紧拓扑相对紧性。依习题 8，拓扑由距离 $D$ 给出，故有收敛子序列，整个 Cauchy 序列就收敛到同一极限。这证明 $D$ 完备；可分性也可直接由有限支、支集在固定可数稠密集、质量为非负有理数的测度族的稠密性得出。具体地，对给定测度按习题 8 d) 的有限网逼近，在每个小块把质量移到邻近的稠密集点，再以有理数逼近各质量。

---
