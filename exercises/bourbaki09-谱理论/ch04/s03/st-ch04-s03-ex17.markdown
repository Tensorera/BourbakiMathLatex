## 题面

设 $n \geqslant 1$ 是整数。我们用 $\mu$ 表示 $\mathbf{R}^n$ 上的勒贝格测度。

**a)** $\mathrm{L}^{2}(\mathbf{R}^{n},\mu)$ 的有界子集 B 是紧的，当且仅当对每个 $\varepsilon>0$ ，存在 $R^{n}$ 的紧子集 K 使得

$$
\int_ {\mathbf {R} ^ {n} - K} | f | ^ {2} + \int_ {\mathbf {R} ^ {n} - K} | \widehat {f} | ^ {2} <   \varepsilon
$$

对所有 $f\in \mathrm{B}$ 成立。

**b)** 设 $k \in N$ 。设 K 是 $R^{n}$ 的紧子集。我们用 $\mathrm{H}_{k}^{2}(\mathrm{K})$ 表示索博列夫空间 $\mathrm{H}_{k}^{2}(\mathbf{R}^{n})$ 的由在紧集 K 外为零的函数组成的闭子空间。典范单射 $\mathrm{H}_{k}^{2}(\mathrm{K}) \to \mathrm{H}_{k}^{2}(\mathbf{R}^{n})$ 是紧的。

## 解答

**(a)** 两个尾部条件刻画的是相对紧，$B$ 再假设闭时才等价于紧。必要性来自有限范数网：每个网点及其 Fourier 变换都在 $L^2$，选择共同大球使这些有限个函数的两种尾小，再用 Plancherel 和网的误差估计得到全族的一致尾部估计。

反过来，对紧集 $K$ 令 $P_K f=1_K f$，令 $Q_K=\mathcal F^{-1}P_K\mathcal F$。$P_KQ_K$ 紧，因为 $P_K\mathcal F^{-1}P_K$ 的积分核为 $1_K(x)1_K(\xi)e^{-2\pi i x\cdot\xi}$（采用正文变换的正号约定），在 $\mathbb R^n\times\mathbb R^n$ 上平方可积，是 Hilbert–Schmidt 算子。且
$$
\|f-P_KQ_Kf\|_2\le\|(I-P_K)f\|_2+\|(I-Q_K)f\|_2 .
$$
两项平方正是题中的两种尾部积分。因此 $B$ 可任意精确地用紧算子作用在它上面的像来逼近。因 $B$ 有界，从这些像的有限范数网可得到 $B$ 的任意精度有限网，故 $B$ 相对紧。若不要求闭，取非零 $f$ 的集合 $\{f/m:m\ge1\}$ 即是满足尾部条件而不紧的反例。

**(b)** 按题面，源是目标 $H_k^2(\mathbb R^n)$ 的闭子空间，使用相同范数；这样的包含只有在源有限维时才可能紧。取含非空开球的紧集 $K$，球内的测试函数给出无限维子空间，例如可在无穷多个两两不交的小球内各取非零测试函数，故命题一般为假。

若将目标的阶降到 $0\le\ell<k$，则 $H_k^2(K)\hookrightarrow H_\ell^2(\mathbb R^n)$ 确实紧。对源的有界族，每个 $|\alpha|\le\ell$ 的弱导数仍支撑在 $K$，且其 $H^{k-|\alpha|}$ 范数一致有界。空间位置尾因此为零，而 Fourier 尾由
$$
\int_{|\xi|>R}|\widehat{\partial^\alpha f}(\xi)|^2\,d\xi
\le C(1+R^2)^{-(k-|\alpha|)}
$$
一致趋零。应用 (a) 给每个导数族在 $L^2$ 中的相对紧，再对有限个导数抽取同一子列，得到在 $H_\ell^2$ 中的收敛。这就是相应的紧嵌入。

---
