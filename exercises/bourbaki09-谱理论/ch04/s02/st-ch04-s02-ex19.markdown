## 题面

除另有说明外，在本节的各习题中，E 表示一个复希尔伯特空间。

设 $\mathrm{X} \subset \mathbf{R}$ 是 $\mathbf{R}$ 的紧子集，$\mu$ 是 $\mathrm{X}$ 上的正测度，而 $u$ 是由 $\mathrm{X}$ 的恒等函数给出的乘法自同态。

我们记 $\mathrm{E}=\mathrm{L}^{2}(\mathrm{X},\mu)$ ，并用 $\mathcal{L}_{s}(\mathrm{E})$ 表示赋有逐点收敛拓扑的 E 的自同态所成的空间。

设 $\varepsilon > 0$。取 $r > 0$ 使得 $\mathrm{X} \subset ] - r, r[$ ，并取 $\ell \geqslant 1$ 使得 $r2^{-\ell} < \varepsilon$ 。对每个整数 $n \in \mathbf{N}$ 以及每个整数 $j$ ，其中 $|j| \leqslant 2^{n + \ell}$ ，令

$$
\mathrm{X} _ {n, j} = \mathrm{X} \cap \Big ] \frac {r j}{2 ^ {n + \ell}}, \frac {r (j + 1)}{2 ^ {n + \ell}} \Big ]
$$

**a)** 对每个整数 $n \in N$，族 $\mathcal{X}_{n} = (\mathrm{X}_{n,j})_{j}$ 是 X 的有限分划；诸集合 $X_{n,j}$ 是可测的且直径 $\leqslant r2^{-n-\ell}$ 。对每个 $n \in N$，分划 $X_{n+1}$ 比分划 $X_{n}$ 更细。因此我们可以对 $(\mathcal{X}_{n})$ 应用上一个习题的结果并沿用其记号，特别是空间 $E_{n}$ 与 $F_{n}$ 以及正交投影算子 $p_{n}$ 与 $q_{n}$ 。诸空间 $E_{n}$ 是有限维的。

**b)** 级数

$$
v = \sum_ {n \in \mathbf {N}} q _ {n} u q _ {n}
$$

在空间 $\mathcal{L}_{s}(\mathrm{E})$ 中收敛；存在 E 的标准正交基 B 使得 $v \in \mathcal{D}_{\mathrm{B}}(\mathrm{E})$ 。

**c)** 自同态 $w = v - u$ 是紧的。（考虑乘法自同态 $u_n$ ，它由函数 $g_n \in \mathrm{E}_n$ 给出，使得对每个整数 $j$ （$|j| \leqslant 2^{n + \ell}$ ）以及所有 $x \in \mathrm{X}_{n,j}$ ，有 $g_n(x) = rj2^{-n - \ell}$ ；然后验证 $\| u - u_n \| \leqslant r2^{-n - \ell}$ 以及 $u_n p_n = p_n u_n$ 。）

## 解答

a) 半开区间（去掉空格）互不交且覆盖 $X$，每一个在下一层拆为两半。直径上界由网格宽度给出。有限格指标函数张成 $E_n$，故可应用习题 18。

b) $q_n$ 两两正交，其和强收敛到 1，所以 $v$ 是各 $q_n u q_n$ 限制的有界直和，分块范数不超过 $\|u\|$。每块有限维且自伴，选其特征基。合并即得标准正交基。

c) 记 $\Phi(T)=\sum q_nTq_n$，是算子范数不超过 1 的线性映射。$u_n$ 与所有 $p_m$（$m\ge n$）交换，因为它在每个第 $m$ 层分格内为常数，且 $u_n$ 保持 $E_n$。因此 $u_n-\Phi(u_n)$ 只在有限维 $E_n$ 上非零。$\|u-u_n\|\le r2^{-n-\ell}$，所以 $u-\Phi(u)$ 是这些有限秩差的范数极限。特别地，$u_0$ 与所有块投影交换，故 $\Phi(u_0)=u_0$，并有 $\|u-\Phi(u)\|\le2r2^{-\ell}$。

---
