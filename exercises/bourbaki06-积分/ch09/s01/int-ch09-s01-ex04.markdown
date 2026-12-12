## 题面

设 $\mathbf{T}$ 是一个集合，$\mathbf{M}$ 是 $\mathbf{T}$ 上的负荷，$\mathbf{E}$ 是实或复巴拿赫空间，p 是满足 $p$$p \geqslant 1$ 的有限实数。记 $\mathcal{F}$ 为从 $\mathbf{T}$ 到 $\mathbf{E}$ 的映射集合，并且对于 $f$$\mathcal{F}$ 或 $\mathcal{F}_{+}(\mathbf{T})$ 中的 f，置 $\mathrm{N}_p(f) = \mathrm{M}(|f|^p)^{1/p}$。

**a)** 对于 $(f_n)_{n\geqslant 1}$ 中元素的每个序列 $\mathcal{F}_{+}(\mathrm{T})$，有 $\mathrm{N}_p\left(\sum_{n\geqslant 1}f_n\right)\leqslant \sum_{n\geqslant 1}\mathrm{N}_p(f_n)$

**b)** 令 $\mathcal{F}^p$ 为满足 $f \in \mathcal{F}$ 有限的 $\mathrm{N}_p(f)$ 的集合。证明 $\mathcal{F}^p$ 是 $\mathcal{F}$ 的线性子空间，$\mathrm{N}_p$ 是 $\mathcal{F}^p$ 上的半范数。证明，满足 $\mathcal{N}$ 的 $f \in \mathcal{F}^p$ 所成的集合 $\mathrm{N}_p(f) = 0$，等于在某个 M-可忽略集之外为零的 $f \in \mathcal{F}$ 所成的集合。证明赋范空间 $\mathcal{F}^p / \mathcal{N}$ 是完备的（参见第 IV 章，第 3 节，第 3号）。

## 解答

**a)** 对有限多个 $f_i$，可设各 $N_p(f_i)$ 有限。取 $a_i=N_p(f_i)+\varepsilon>0$ 及 $S=\sum_i a_i$。用 $z\mapsto z^p$ 的凸性给出逐点估计
$$
\left(\sum_i f_i\right)^p
\le S^{p-1}\sum_i a_i^{1-p} f_i^p.
$$
它对扩充非负值也成立。由负荷的单调性和有限次可加性，右边的负荷不超过 $S^{p-1}\sum_i a_i^{1-p}N_p(f_i)^p\le S^p$。令 $\varepsilon\downarrow0$ 得有限和不等式。再用负荷对递增的有限部分和的 $p$ 次幂取极限，得无限和结论。

**b)** 由 $|f+g|\le|f|+|g|$、a) 及齐次性，$\mathcal F^p$ 为线性空间，$N_p$ 为半范数。由习题 2(c)，$N_p(f)=0$ 等价于 $\{|f|^p>0\}$ 是 $M$-可忽略的，即等价于 $f$ 在可忽略集外为零，故所给商范数的核正是 $\mathcal N$。

对于商中的 Cauchy 序列，取代表构成的子序列 $f_j$ 使 $\sum_j N_p(f_{j+1}-f_j)<\infty$。令 $H=\sum_j|f_{j+1}-f_j|$，由 a) 有 $M(H^p)<\infty$，故由习题 2(d) 知 $H$ 在可忽略集外有限。在其外，$f_j(t)$ 在 Banach 空间内逐点收敛，令极限为 $f(t)$，在可忽略集上任取零值。由习题 2(e) 可只在其外估计，于是
$$
N_p(f-f_j)\le N_p\left(\sum_{k\ge j}|f_{k+1}-f_k|\right)
\le\sum_{k\ge j}N_p(f_{k+1}-f_k)\to0 .
$$
这也保证 $f\in\mathcal F^p$。Cauchy 序列有收敛子序列便全列收敛，商完备。

---
