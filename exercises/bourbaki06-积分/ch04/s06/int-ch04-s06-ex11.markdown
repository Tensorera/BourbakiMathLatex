## 题面

设 $g$ 是数值函数 $\geqslant 0$，属于 $\mathcal{L}^p$（$1 \leqslant p < +\infty$）。用 $I_g$ 表示函数 $f \in \mathcal{L}_F^p$（满足 $|f| \leqslant g$）组成的集。

**a)** 证明在 $I_{g}$ 上，p 阶平均收敛拓扑与依测度收敛拓扑相同。

**b)** 若 $p \leqslant q < r$（相应地 $q < r \leqslant p$），证明在集合 $I_g \cap \mathcal{L}_F^q \cap \mathcal{L}_F^r$ 上，$q$ 阶平均收敛拓扑粗于（相应地细于）$r$ 阶平均收敛拓扑（对该集合中的两个函数 $f, f_0$，写出 $|f - f_0|^q \leqslant |f - f_0|^s(2g)^{q-s}$，并适当选取 $s$ 与共轭指数对，利用 Hölder 不等式）。用例子证明这些拓扑可以互异（参见习题 8）。

**c)** 设 $\mu$ 是 $X = ]0, +\infty[$ 上的 Lebesgue 测度；函数

$$
g (x) = \left(x (\log^ {2} x + 1)\right) ^ {- 1 / p}
$$

属于 $\mathcal{L}^p$，但不属于任何 $\mathcal{L}^q$（$q \neq p$）。证明若 $q \neq p$，则 $q$ 阶平均收敛拓扑（在集合 $\mathrm{I}_g \cap \mathcal{L}^q$ 上）异于依测度收敛拓扑。

## 解答

**a)** 两元素之差的范数函数由 $2g$ 控制。依 $p$ 阶平均收敛蕴含依测度收敛，由 Chebyshev 不等式可见。反向，对任意 $\varepsilon>0$，先取紧集 $K$ 使 $\int_{X\setminus K}(2g)^p<\varepsilon$，然后在 $K$ 上按 $|\mathbf f-\mathbf f_0|>\eta$ 与否分割。小值部分的积分至多为 $\eta^p\mu(K)$，取 $\eta$ 小可令它小于 $\varepsilon$。对大值部分用 $(2g)^p$ 的积分绝对连续性。当依测度差异足够小时，该部分的积分也小于 $\varepsilon$。这适用于邻域，故证明拓扑相同。

**b)** 写 $u=|\mathbf f-\mathbf f_0|$，有 $N_p(u)\le2N_p(g)$。若 $p\le q<r$，当 $p<q$ 时选 $1/q=(1-\theta)/p+\theta/r$，则由 Hölder $N_q(u)\le N_p(u)^{1-\theta}N_r(u)^\theta$；$q=p$ 时仍由该公式不能取正的 $\theta$。此端点用 a)：依 $r$ 阶收敛蕴含依测度收敛（含 $r=\infty$），继而依 $p$ 阶收敛。若 $q<r<p$，同理用 $1/r=(1-\theta)/p+\theta/q$；若 $r=p$ 用 a) 及 Chebyshev。$r=\infty$ 的插值由直接控制最高次幂得到。

**c)** 令 $z=\log x$，则 $\int g^p=\int_{\mathbf R}(1+z^2)^{-1}\,dz<\infty$，而 $\int g^q=\int_{\mathbf R}e^{(1-q/p)z}(1+z^2)^{-q/p}\,dz$ 对有限 $q\ne p$ 在某端发散。$g$ 在 $0$ 附近本性无界，故也不属于 $\mathcal L^\infty$。

若 $q>p$，取区间 $J_n=(1/(2n),1/n)$，令 $u_n=(2n)^{1/q}\mathbf1_{J_n}$；若 $q=\infty$ 系数为 $1$。由 $g(x)$ 在这些区间上一致有数量级 $n^{1/p}(\log n)^{-2/p}$，有 $u_n\le g$ 对充分大的 $n$ 成立。这时 $N_q(u_n)=1$，但 $N_p(u_n)\to0$。若 $q<p$，取 $J_n=(n,2n)$ 及 $u_n=n^{-1/q}\mathbf1_{J_n}$，用 $g$ 在其上的数量级 $n^{-1/p}(\log n)^{-2/p}$ 得 $u_n\le g$ 最终成立，仍有 $N_q=1$ 而 $N_p\to0$。所以两种拓扑确实有别。此构造也给出 b) 的严格例子：若 $p\le q<r$ 用前一构造将较大指数 $r$ 归一为 $1$，若 $q<r\le p$ 用后一构造将较小指数 $q$ 归一为 $1$，另一指数的范数分别趋于零。

---
