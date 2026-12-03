## 题面

设 $E$ 是由所有实数序列 $x = (\xi_n)_{n \geqslant 0}$ （使通项为 $\xi_n$ 的级数收敛）组成的空间。令 $\| x \| = \sup_n | \sum_{k=0}^n \xi_k |$ 。

**a)** 证明 $\| x\|$ 是 E 上的一个范数，且 E 对这个范数是完备的。

**b)** 证明：向量空间 $\ell^1 (\mathbf{N})$ （I, 第 4 页）作为 E 的子空间（对 E 的拓扑而言）是处处稠密的；$\ell^1 (\mathbf{N})$ 上由范数 $\| x\| _1 = \sum_{n = 0}^{\infty}|\xi_n|$ 定义的拓扑严格地比 E 的拓扑所诱导的拓扑细。

**c)** 设 $(\mathbf{P}_n)$ 是 $\mathbf{N} \times \mathbf{N}$ 的有限子集的递增序列，构成 $\mathbf{N} \times \mathbf{N}$ 的一个覆盖。对每个 $x = (\xi_n) \in \mathrm{E}$ 及每个 $y = (\eta_n) \in \ell^1(\mathbf{N})$ ，令 $f_n(x, y) = \sum_{(i,j) \in \mathbf{P}_n} \xi_i \eta_j$ 。那么，序列 $(f_n(x, y))$ 对每对 $(x, y) \in \mathrm{E} \times \ell^1(\mathbf{N})$ 都趋于一个极限，当且仅当对这些对 $(x, y)$ 中的每一对，序列 $(f_n(x, y))$ 有界；此时 $f_n(x, y)$ 的极限等于 $\left(\sum_{n=0}^{\infty} \xi_n\right) \left(\sum_{n=0}^{\infty} \eta_n\right)$ 。

（利用 III, 第 48 页, 习题 13, c)，证明双线性型的序列 $(f_n)$ 等度连续，并注意它在子空间 $\ell^1 (\mathbf{N})\times \ell^1 (\mathbf{N})$ 中收敛；再利用 $b).$ 完成论证。）$d)$ 对每个 $j\in \mathbf{N}$ ，令 $\rho_{jn}$ 为 $\mathbf{N}$ 的闭区间的最小个数，使这些闭区间的并是 $\mathbf{P}_n\cap (\mathbf{N}^{\prime}\times \{j\})$ 在 $\mathbf{N}$ 上的投影；令 $\rho_{n} = \sup_{j\in \mathbf{N}}\rho_{jn}$ 。证明在 $c)$ 中得到的条件等价于 $\sup_n\rho_n < + \infty$ 。（若 $\phi_n$ 是 $\mathbf{P}_n$ 的特征函数，证明

双线性型 $f_{n}$ 的范数是 $\sup_{j\in \mathbf{N}}\big(\sum_{i = 0}^{\infty}|\rho_n(i,j) - \phi_n(i + 1,j)|\big).$

## 解答

---
