## 题面

设 H 是拓扑空间 T 上有界正测度组成的一个集合。假设 $\sup_{\mu\in H}\mu^{\bullet}(T)$ 有限，并且对每个 $\varepsilon>0$，存在 T 的一个紧子集 K

使得 $\sup_{\mu \in \mathbf{H}}\mu^{\bullet}(\mathrm{T} - \mathrm{K}) < \varepsilon$。证明上一习题的条件 (V) 是

满足的。设 $\mathfrak{U}$ 为 H 上的一个超滤子。测度 $\pi$ 按上一习题中的方式定义。

**a)** 证明 $\pi^{\bullet}(g) \geqslant \lim_{\mu, \mathfrak{U}} \mu^{\bullet}(g)$ 对 T 上的每个上半连续有界正函数 $g$ 成立。由此推出，$\pi^{\bullet}(f) = \lim_{\mu, \mathfrak{U}} \mu^{\bullet}(f)$ 对 T 上每个有界函数 $f$（其不连续点集为 $\pi$ -可忽略）成立。

**b)** 当 T 完全正则时，由 a) 推出 H 对紧拓扑是相对紧的（这为 No. 5 的 Th. 1 在正测度的情形提供了一个新的证明）。

## 解答

**a)** 总质量一致有界直接保证 (V)，而所构造的 $\pi$ 也有界。给定非负有界上半连续 $g$，设 $\|g\|_\infty\le M$，并选紧集 $K$ 使 $\sup_{\mu\in H}\mu(T\setminus K)<\varepsilon$。$g\mathbf1_K$ 是紧支集上半连续函数，故由习题 6 d)，
\[
\lim_{\mu,\mathfrak U}\mu^\bullet(g)\le
\lim_{\mu,\mathfrak U}\mu^\bullet(g\mathbf1_K)+M\varepsilon
\le\pi^\bullet(g)+M\varepsilon.
\]
令 $\varepsilon\downarrow0$。对任意题设的有界 $f$，加常数可先令其非负（亦可先由常函数 $1$ 验证总质量收敛）。下和上半连续包络 $f_*,f^*$ 夹住 $f$，且在连续点都等于 $f$。由于例外点集 $\pi$ 零，两个包络的 $\pi$ 积分相同。习题 6 的下半连续不等式与刚证的上半连续不等式给
\[
\pi^\bullet(f_*)\le\lim_{\mu,\mathfrak U}\mu^\bullet(f)\le\pi^\bullet(f^*).
\]
两端同值，得到等式。

**b)** 对所有有界连续测试函数应用 **a)**，即每个 $H$ 上超滤子都在有界正测度空间中紧收敛。由超滤子相对紧判据，$H$ 相对紧。

---
