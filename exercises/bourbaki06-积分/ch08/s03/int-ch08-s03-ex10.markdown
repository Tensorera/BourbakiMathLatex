## 题面

对局部紧空间 T，用 $\mathcal{C}^{\infty}(T)$ 表示 T 上有界连续数值函数所成的 Banach 空间。称 $\mathcal{M}^{1}(T)$ 的子集 H 是挤压的，如果对每个 $\varepsilon > 0$ ，存在 T 的一个紧子集 K，使得 $|\mu|(T - K) \leqslant \varepsilon$ 对所有 $\mu \in H$ 都成立。

**a)** 证明：若 $\mathcal{M}^{1}(G)$ 的子集 H 是挤压的，且对 $\mathcal{M}^{1}(T)$ 的范数所定义的拓扑有界，则它对拓扑 $\sigma(\mathcal{M}^{1}(T),\mathcal{C}^{\infty}(T))$ 是相对紧的（注意 H 对 $\sigma(\mathcal{M}^{1}(T),\mathcal{K}(T))$ 是相对紧的）。

**b)** 再假设 T 是仿紧的，反之证明：若 H 是 $\mathcal{M}^1 (\mathrm{T})$ 中对 $\sigma (\mathcal{M}^1 (\mathrm{T}),\mathcal{C}^\infty (\mathrm{T}))$ 相对紧的子集，则 H 对 $\mathcal{M}^1 (\mathrm{T})$ 的范数有界且是挤压的。（先考虑 $\mathbf{T} = \mathbf{N}$ 的情形，应用 Ch. V, §5 的 Exer. 15。然后考察 T 在无穷处可数、是一列相对紧开集 $(\mathrm{U}_n)$ （满足 $\overline{\mathrm{U}}_n\subset \mathrm{U}_{n + 1}$ ）之并的情形。用反证法证明，可以化归为这样的情形：对每个 $n$ 存在一个定义在 T 上的连续数值函数 $f_{n}$ ，其支集包含在 $\mathrm{U}_{n + 1} - \overline{\mathrm{U}}_n$ 中，满足 $\| f_n\| \leqslant 1$ ，并且存在一列属于 H 的测度 $(\mu_n)$ ，使得 $\mu_{n}(f_{n})\geqslant a > 0$ 对所有 $n$ 成立。于是考虑连续映射 $u:\mathrm{L}^{1}(\mathbf{N})\to \mathcal{C}^{\infty}(\mathrm{T})$

使得 $u((\xi_n)) = \sum_{n=0}^{\infty} \xi_n f_n$ ，并与对 $T = N$ 已证明的结果相矛盾。

通过考虑 $u$ 的转置。最后，当 $T$ 是任意的仿紧局部紧空间时，$T$ 是一族在无穷处可数的局部紧空间 $(T_{\alpha})$ 的拓扑和；对每个 $\alpha$ ，令 $m_{\alpha} = \sup_{\mu \in H} |\mu|(T_{\alpha})$ ；用反证法并利用前一种情形证明，必然有 $m_{\alpha} = 0$ ，除对可数无穷多个指标 $\alpha$ 外。）

**c)** 证明 $b$ ) 的结论对 Ch. IV, §4 的 Exer. 16 h) 中定义的非仿紧局部紧空间不成立。

## 解答

---
