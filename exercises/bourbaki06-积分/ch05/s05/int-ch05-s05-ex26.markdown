## 题面

设 $\mu_1, \ldots, \mu_m$ 为局部紧空间 $T$ 上有限个测度，它们可写成形式 $\mu_k = f_k \cdot \mu$，其中 $\mu$ 是一个测度 $\geqslant 0$ 且 $|f_k| \leqslant 1$（No. 9）。

**a)** 设 $\Phi$ 为定义在 $\mathbf{R}^m$ 上且正齐次的函数所成之集，且使 $u(f_1, \ldots, f_m)$ 是局部 $\mu$ -可积的（对每个函数 $u \in \Phi$）。证明：若函数序列 $(u_n)$（属于 $\Phi$）在 $\mathbf{R}^m$ 的每个紧子集上一致收敛于一个函数 $u$，则 $u(\mu_1, \ldots, \mu_m)$ 是测度序列 $u_n(\mu_1, \ldots, \mu_m)$ 在 $\mathcal{M}(\mathrm{T})$ 的拟强拓扑下的极限（Ch. III, §1, 习题 8）。

**b)** 假设 $u \in \Phi$ 在 $\mathbf{R}^m$ 上连续。证明映射

$$
(\mu_ {1}, \dots , \mu_ {m}) \mapsto u (\mu_ {1}, \dots , \mu_ {m})
$$

把 $(\mathcal{M}(\mathrm{T}))^m$ 映入 $\mathcal{M}(\mathrm{T})$ 的这一映射对拟强拓扑连续（先考察 $u$ 为 Lipschitz 函数的情形；然后利用 $a$ ) 与 Stone--Weierstrass 定理）。

**c)** 假设 $u$ 在 $\mathbf{R}^m$ 上连续。设 $g$ 为 $\mathcal{H}(\mathrm{T})$ 中任一函数，$K$ 为其支集。对每个 $\varepsilon > 0$，证明存在一个由相对紧集组成的有限开覆盖 $(A_i)$（它覆盖 $K$），使得对每个有限开覆盖 $(B_j)$（它覆盖 $K$ 且比 $(A_i)$ 更细），以及对连续映射 $(h_j)$（从 $T$ 到 {}0,1{}）的每个族——其中 $h_j$ 的支集含于 $B_j$，且 $\sum_{j} h_j(t) = 1$ 在 $K$ 上成立——都有

$$
\left| \int g \cdot u (f _ {1}, \dots , f _ {m}) d \mu - \sum_ {j} u \left(\int g h _ {j} f _ {1} d \mu , \dots , \int g h _ {j} f _ {m} d \mu\right) \right| \leqslant \varepsilon
$$

（先考察 $u$ 为 Lipschitz 函数且诸 $f_k$ 连续的情形，然后过渡到 $u$ 为 Lipschitz 函数且诸 $f_k$ 局部可积的情形，最后利用 Stone--Weierstrass 定理处理一般情形）。

**d)** 在 $\mathbf{R}^2$ 中，设 $u(x_1, x_2)$ 为正齐次函数，它等于 $\sqrt{x_1^2 + x_2^2}$（当 $x_1 / x_2$ 为无理数时），在相反情形等于 0。设 $\mu$ 为 $\mathrm{T} = [0, 1]$ 上的 Lebesgue 测度，并设 $\nu$ 为 $\mathrm{T}$ 上由 $d\nu(t) = t d\mu(t)$ 定义的测度。证明：若 $g$ 是一个连续且 $\geqslant 0$ 的函数（在 $\mathrm{T}$ 上），则 $\sum_{j} u\left( \int gh_j d\mu, \int gh_j d\nu \right)$ 不趋于任何

关于 g 的支集的有限开覆盖所成的有向集的极限。

## 解答

记 \(F=(f_1,\ldots,f_m)\)，把本题函数作用理解为 \(u(\mu_1,\ldots,\mu_m)=u(F)\cdot\mu\)。换共同基测度不改变所得测度，由正齐次性和密度链法则直接验证。

**(a)** \(u_n\) 在 \([-1,1]^m\) 上一致趋于 \(u\)，因此 \(u_n(F)\to u(F)\) 一致，且 \(u(F)\) 局部可积，因它在任意紧集上与一个局部可积项相差有界。若 \(\varphi\in\mathcal K_+(T)\)，则变差半范数满足
\[
 |(u_n(F)-u(F))\cdot\mu|(\varphi)
 \le\sup_{[-1,1]^m}|u_n-u|\ \mu(\varphi)\longrightarrow0.
\]
故正是拟强收敛。

**(b)** 对两组测度 \(\mu_i,\eta_i\)，取共同基 \(\rho=\sum_i(|\mu_i|+|\eta_i|)\)，其密度向量 \(F,G\) 均在单位立方内。设 \(M\) 为 \(u\) 在其上的最大绝对值，\(\omega(\delta)\) 为连续模。对 \(\varphi\in\mathcal K_+(T)\)，按 \(|F-G|\le\delta\) 及其补集分割，得到
\[
 |u(\mu_i)-u(\eta_i)|(\varphi)
 \le\omega(\delta)\rho(\varphi)
 +\frac{2M}{\delta}\sum_i|\mu_i-\eta_i|(\varphi),
\]
使用向量一范数即可。对 \(\eta_i\) 拟强趋于 \(\mu_i\)，\(\rho(\varphi)\) 有共同界。先取小 \(\delta\)，再使第二项任意小，得到连续性。

**(c)** 若 \(g\) 可变号而 \(u\) 只正齐次，原式一般失败。取紧 \(T\) 上非零有限 \(\mu\)，\(m=1,\ f_1=1,\ u(x)=|x|,\ g=-1\)。第一项为 \(-\mu(T)\)，和式为 \(+\mu(T)\)，每个分划都相差 \(2\mu(T)\)。结论在 \(g\ge0\) 时成立，也在 \(u\) 奇且 \(g\) 为实值时成立，证明如下。

先设 \(F\) 连续，并在 \(K\) 的各相对紧开覆盖成员内使它的振幅任意小。给定从属细分 \((h_j)\)，记 \(a_j=\int |g|h_j\,d\mu\)。若 \(a_j=0\) 该项为零；否则取 \(t_j\in B_j\cap K\)。向量
\[
 a_j^{-1}\int gh_jF\,d\mu
 \quad\text{与}\quad
 a_j^{-1}\Bigl(\int gh_j\,d\mu\Bigr)F(t_j)
\]
相距至多该成员中的振幅，且均在同一有界立方内。由 \(u\) 一致连续和正齐次，比较它们后产生的误差至多 \(a_j\omega(\delta)\)。在 \(g\ge0\) 或 \(u\) 奇的条件下，第二个向量经 \(u\) 再乘 \(a_j\) 等于 \((\int gh_j)u(F(t_j))\)。它与 \(\int gh_j u(F)\) 的误差同样至多 \(a_j\omega(\delta)\)。求和并用 \(\sum_j a_j=\int |g|\)，得一致所需估计。

一般 \(F\) 的各坐标在 \(K\) 上有界且可测，以有界连续向量 \(G\) 在 \(\int |g|\,|F-G|\,d\mu\) 的意义任意逼近，可由紧支撑连续函数在有限限制测度的 \(L^1\) 中稠密并截断到同一立方得到。对左边，按 \(|F-G|\le\delta\) 或 \(>\delta\) 分割，误差至多
\(\omega(\delta)\int|g|+(2M/\delta)\int|g|\,|F-G|\)。
右边各项用同一个 \(a_j\) 归一化；归一化向量差的加权和至多 \(\int|g|\,|F-G|\)，故同一估计对右边成立，且独立于分划。先选 \(\delta\) 与 \(G\) 控制这两误差，再对 \(G\) 选如上有限覆盖，结论即得。

**(d)** 应排除 \(g\equiv0\)，此时所有和式都为零。现设 \(g\ge0\) 连续且非零。对任意有限开覆盖，先取从属分划 \((h_j)\)。每个质量正的测度 \(d\eta_j=gh_j\,dt\) 在一个区间内有严格正的密度，因此归一化后的均值 \(m_j\in(0,1)\) 且方差 \(\sigma_j^2>0\)。

可将每个正质量项分成两个从属同一开集的项 \(h_j a(t),h_j(1-a(t))\)，其中 \(a(t)=c+d(t-m_j)\)。在 \(0<c<1\) 且 \(d\) 足够小时，\(0\le a\le1\)。两项对应的新均值分别为
\[
 m_j+\frac{d\sigma_j^2}{c},\qquad
 m_j-\frac{d\sigma_j^2}{1-c}.
\]
因此可让两均值为所选的、分别略高和略低于 \(m_j\) 的任意两个数，只要偏差都足够小且彼此比例接近 \(1\)。确实，令 \(c\) 为向下偏差除以两偏差之和，再令 \(d=c\) 乘向上偏差后除以方差即可。可同时选两个有理数，也可同时选两个无理数。分裂后仍是从属同一覆盖（或重复其成员所成细覆盖）的单位分解。

选全部均值为有理数时，积分坐标的正比值 \(x_1/x_2\) 为均值的倒数，亦为有理数，故和为零。选全部均值为无理数时，每个非零项贡献其 Euclid 范数，至少是该项的第一坐标。故和至少为 \(\int g\,dt>0\)。在任意覆盖之后都有这两种细分，因此不存在所述极限。

---
