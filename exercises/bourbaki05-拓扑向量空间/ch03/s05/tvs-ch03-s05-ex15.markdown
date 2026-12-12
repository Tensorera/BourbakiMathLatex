## 题面

设 $E$ 是由所有实数序列 $x = (\xi_n)_{n \geqslant 0}$ （使通项为 $\xi_n$ 的级数收敛）组成的空间。令 $\| x \| = \sup_n | \sum_{k=0}^n \xi_k |$ 。

**a)** 证明 $\| x\|$ 是 E 上的一个范数，且 E 对这个范数是完备的。

**b)** 证明：向量空间 $\ell^1 (\mathbf{N})$ （I, 第 4 页）作为 E 的子空间（对 E 的拓扑而言）是处处稠密的；$\ell^1 (\mathbf{N})$ 上由范数 $\| x\| _1 = \sum_{n = 0}^{\infty}|\xi_n|$ 定义的拓扑严格地比 E 的拓扑所诱导的拓扑细。

**c)** 设 $(\mathbf{P}_n)$ 是 $\mathbf{N} \times \mathbf{N}$ 的有限子集的递增序列，构成 $\mathbf{N} \times \mathbf{N}$ 的一个覆盖。对每个 $x = (\xi_n) \in \mathrm{E}$ 及每个 $y = (\eta_n) \in \ell^1(\mathbf{N})$ ，令 $f_n(x, y) = \sum_{(i,j) \in \mathbf{P}_n} \xi_i \eta_j$ 。那么，序列 $(f_n(x, y))$ 对每对 $(x, y) \in \mathrm{E} \times \ell^1(\mathbf{N})$ 都趋于一个极限，当且仅当对这些对 $(x, y)$ 中的每一对，序列 $(f_n(x, y))$ 有界；此时 $f_n(x, y)$ 的极限等于 $\left(\sum_{n=0}^{\infty} \xi_n\right) \left(\sum_{n=0}^{\infty} \eta_n\right)$ 。

（利用 III, 第 48 页, 习题 13, c)，证明双线性型的序列 $(f_n)$ 等度连续，并注意它在子空间 $\ell^1 (\mathbf{N})\times \ell^1 (\mathbf{N})$ 中收敛；再利用 $b).$ 完成论证。）$d)$ 对每个 $j\in \mathbf{N}$ ，令 $\rho_{jn}$ 为 $\mathbf{N}$ 的闭区间的最小个数，使这些闭区间的并是 $\mathbf{P}_n\cap (\mathbf{N}^{\prime}\times \{j\})$ 在 $\mathbf{N}$ 上的投影；令 $\rho_{n} = \sup_{j\in \mathbf{N}}\rho_{jn}$ 。证明在 $c)$ 中得到的条件等价于 $\sup_n\rho_n < + \infty$ 。（若 $\phi_n$ 是 $\mathbf{P}_n$ 的特征函数，证明

双线性型 $f_{n}$ 的范数是 $\sup_{j\in \mathbf{N}}\big(\sum_{i = 0}^{\infty}|\rho_n(i,j) - \phi_n(i + 1,j)|\big).$

## 解答

**a)** 令 $s_n(x)=\sum_{k=0}^n\xi_k$。映射 $x\mapsto(s_n(x))$ 将 $E$ 线性双射到收敛序列空间 $c$，逆映射取首项及相邻差。它按题设范数为等距映射，而 $c$ 是 $\ell^\infty$ 的闭子空间，故 $E$ 是 Banach 空间。

**b)** 对 $x\in E$，截断到有限支撑后的误差范数为 $\sup_{m>N}|s_m(x)-s_N(x)|$，趋于零。因此 $\ell^1$ 稠密。$\|x\|\le\|x\|_1$，故 $\ell^1$ 范数拓扑更细。取前 $2m$ 项为交替的 $1,-1$、其余为零，所得序列的 $\|\cdot\|$ 为 $1$，但 $\|\cdot\|_1=2m$，故反向不连续。

**c)** 若 $f_n$ 逐点有极限，则当然逐点有界。反过来，若逐点有界，对每个固定 $x$ 在 Banach 空间 $\ell^1$ 上用一致有界原理，得到 $f_n(x,\cdot)$ 在单位球上一致有界。再对 $\{f_n(\cdot,y):\|y\|_1\le1,n\ge0\}$ 在 Banach 空间 $E$ 上用一致有界原理，得到 $\sup_n\|f_n\|<\infty$。当 $x,y\in\ell^1$ 时，双重级数绝对收敛，而有限集合 $P_n$ 递增覆盖所有指标，故有限和收敛到两级数之积。按 b) 用有限支撑截断逼近任意 $x\in E$。上面的统一范数界控制 $f_n$ 的误差，而 $x\mapsto\lim_ns_n(x)$ 也连续，故所述收敛与极限公式延拓到全 $E\times\ell^1$。

**d)** 用 $\phi_n$ 表示 $P_n$ 的示性函数。题文公式首项的 $\rho_n(i,j)$ 应为 $\phi_n(i,j)$。对每个有限列，按 $s_{-1}=0$ 作分部求和，
$$
\sum_i\phi_n(i,j)\xi_i
=\sum_{i\ge0}(\phi_n(i,j)-\phi_n(i+1,j))s_i(x).
$$
取 $\|x\|\le1$，有限多个 $s_i(x)$ 可分别取上述系数的符号，其余可补成收敛序列。因此列泛函的范数恰为右侧系数的绝对值和。再对 $\|y\|_1\le1$ 取上确界，即为各列泛函范数的上确界，因为可用单坐标 $y$ 取到任一列。因此
$$
\|f_n\|=\sup_j\sum_{i\ge0}|\phi_n(i,j)-\phi_n(i+1,j)|.
$$
一列中每一段连续的 $1$ 贡献两个跳变，唯独从 $i=0$ 开始的一段没有左跳变。故该和等于 $2\rho_{jn}-\phi_n(0,j)$。于是 $\sup_n\|f_n\|<\infty$ 当且仅当 $\sup_n\rho_n<\infty$，由 c) 的论证，这与 c) 中的两个等价条件一致。

---
