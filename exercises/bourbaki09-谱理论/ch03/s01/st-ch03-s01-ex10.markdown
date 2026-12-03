## 题面

仅在习题 1 至 5 中，K 表示一个完备的非阿基米德、非离散的赋值域，其赋值记为 $x \mapsto |x|$ 。我们还用 $\mathrm{G} \subset \mathbf{R}_{+}^{*}$ 表示 $\mathrm{K}^{*}$ 在映射 $x \mapsto |x|$ 下的像。所考虑的巴拿赫空间都是 $\mathrm{K}$ 上的巴拿赫空间。

设 p 和 r 是满足 $1 \leqslant p < r$ 的实数。设 u 是从 $\ell_{\mathrm{K}}^{r}(\mathbf{N})$ 到 $\ell_{\mathrm{K}}^{p}(\mathbf{N})$ 的一个连续线性映射。

我们用 $r_{n}$（相应地，$p_{n}$）表示投影

$$
(x _ {i}) _ {i \in \mathbf {N}} \mapsto (x _ {0}, \ldots , x _ {n - 1}, 0, 0, \ldots)
$$

到 $\ell_{\mathrm{K}}^{r}(\mathbf{N})$ 上（相应地，到 $\ell_{\mathrm{K}}^{p}(\mathbf{N})$ 上）。我们用 $\| \cdot \| _p$（相应地，$\| \cdot \| _r$）表示 $\ell_{\mathrm{K}}^{p}(\mathbf{N})$（相应地，$\ell_{\mathrm{K}}^{r}(\mathbf{N})$）上的范数。

**a)** 证明对每个 $n \in \mathbf{N}$ ，有 $\|p_n u(1 - r_m)\| \to 0$（当 $m \to +\infty$），其中 1 表示 $\ell_{\mathrm{K}}^{r}(\mathbf{N})$ 的恒同态射。

**b)** 对 $n$ 、 $m \in \mathbf{N}$ ，令 $u_{n,m} = (1 - p_n)u(1 - r_m)$ 。设 $\alpha = (\alpha_n)_{n \in \mathbf{N}}$ 是一个严格正实数的序列，满足 $\|\alpha\|_r = 1$ 且 $\alpha$ 不属于 $\ell_{\mathrm{K}}^p(\mathbf{N})$，并设 $(\varepsilon_n)$ 是一个严格正实数的序列，使得级数 $\sum \varepsilon_n\alpha_n$ 收敛。

若 $u$ 不是紧的，证明存在 $\delta > 0$ 、整数的严格递增序列 $(n_i)_{i \in \mathbf{N}}$ 与 $(m_i)_{i \in \mathbf{N}}$，以及两个序列：$(x_i)_{i \in \mathbf{N}}$（由 $\ell_{\mathrm{K}}^r(\mathbf{N})$ 的元素组成）与 $(y_i)_{i \in \mathbf{N}}$（由 $\ell_{\mathrm{K}}^p(\mathbf{N})$ 的元素组成），具有下列性质：

**(i)** 有 $\|x_{i}\|_{r}=1$ 对所有 $i\in N$ 成立；

**(ii)** 集合 $S_{i} = \{n \in N \mid x_{i,n} \neq 0\}$ 两两不相交，且集合 $T_{i} = \{n \in N \mid y_{i,n} \neq 0\}$ 两两不相交；

**(iii)** 有 $\| y_i\| _p\geqslant \delta$

**(iv)** 有 $\|u(x_{i})\|_{q} > \delta - 2\varepsilon_{i}$ 。

（用归纳法进行证明，并利用公式

$$
u = u _ {n, m} + p _ {n} u (1 - r _ {m}) + (1 - p _ {n}) u r _ {m} + p _ {n} u q _ {m}
$$

对 N 中的 n 和 m。）

**c)** 用反证法推出 u 是紧的（"皮特定理"）。

**d)** 证明 $\ell_{\mathrm{K}}^{p}(\mathbf{N})$ 到 $\ell_{\mathrm{K}}^{r}(\mathbf{N})$ 的典范单射不是紧的。

**e)** 设 p 和 r 是满足 $1 \leqslant p \leqslant r \leqslant +\infty$ 的实数。证明 $\ell_{\mathrm{K}}^{r}(\mathbf{N})$ 同构于 $\ell_{\mathrm{K}}^{p}(\mathbf{N})$ 当且仅当 p = r。

## 解答

**a)** 因 $1<r<\infty$，$p_nu$ 的有限多个坐标泛函都由 $\ell^{r'}$ 序列给出（$1/r+1/r'=1$）。各序列在第 $m$ 项以后的 $\ell^{r'}$ 范数趋零，故由 Hölder 不等式及有限个坐标的 $\ell^p$ 范数估计，得 $\|p_nu(1-r_m)\|\to0$。

**b)** 设 $u$ 不紧，令 $d>0$ 为它到范数闭的紧算子子空间的距离。因 $u-u_{n,m}$ 有限秩，有 $\|u_{n,m}\|\ge d$。取 $\delta=d/4$。在前一个输出块之后指定起点 $n_i$；用 a) 将输入起点 $m_i$ 取到前一个输入块之后且使 $\|p_{n_i}u(1-r_{m_i})\|<\varepsilon_i$。由 $\|u_{n_i,m_i}\|\ge d$ 和有限支撑向量稠密，可在该输入尾部取有限支撑单位向量 $x_i$，使 $\|(1-p_{n_i})u x_i\|_p>2\delta$。再把后者截断到某个有限输出块得 $y_i$，使误差小于 $\min(\delta,\varepsilon_i)$。于是 $\|y_i\|_p\ge\delta$ 且
$$
\|u x_i-y_i\|_p<2\varepsilon_i.
$$
下一次的输出起点取在这个输出块之后，于是所有需要的支撑分别互不相交，且递增指标可严格递增。印本 (iv) 的 $q$ 没有定义；以上较强的估计推出使用 $p$ 的版本。印本分解式最后一项也应为 $p_nur_m$。

**c)** 由于支撑互不相交，$\sum_i\alpha_i x_i$ 在 $\ell^r$ 中收敛，故 $\sum_i\alpha_i u x_i$ 在 $\ell^p$ 中收敛。由 b) 的误差估计及 $\sum_i\alpha_i\varepsilon_i<\infty$，$\sum_i\alpha_i y_i$ 也应收敛。然而其部分和的 $p$ 次范数至少为 $\delta^p\sum_{i\le N}\alpha_i^p$，趋于无穷，矛盾。因此 $u$ 紧。

**d)** 典范单射将 $\ell^p$ 的单位坐标向量变为 $\ell^r$ 中同样的坐标向量，它们之间距离恒为 $2^{1/r}$（$r=\infty$ 时为 $1$），故无收敛子列。

**e)** 若 $p<r<\infty$ 且两空间同构，则从 $\ell^r$ 到 $\ell^p$ 的同构由 c) 必紧，复合其连续逆便使恒等紧，矛盾。若 $p<r=\infty$，$\ell^p$ 可分，而 $\ell^\infty$ 的 $\{0,1\}^{\mathbb N}$ 是不可数的 $1$-分离集，故不可分。$p=r$ 时同构。

---
