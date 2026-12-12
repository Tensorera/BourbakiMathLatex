## 题面

对局部紧空间 T，用 $\mathcal{C}^{\infty}(T)$ 表示 T 上有界连续数值函数所成的 Banach 空间。称 $\mathcal{M}^{1}(T)$ 的子集 H 是挤压的，如果对每个 $\varepsilon > 0$ ，存在 T 的一个紧子集 K，使得 $|\mu|(T - K) \leqslant \varepsilon$ 对所有 $\mu \in H$ 都成立。

**a)** 证明：若 $\mathcal{M}^{1}(G)$ 的子集 H 是挤压的，且对 $\mathcal{M}^{1}(T)$ 的范数所定义的拓扑有界，则它对拓扑 $\sigma(\mathcal{M}^{1}(T),\mathcal{C}^{\infty}(T))$ 是相对紧的（注意 H 对 $\sigma(\mathcal{M}^{1}(T),\mathcal{K}(T))$ 是相对紧的）。

**b)** 再假设 T 是仿紧的，反之证明：若 H 是 $\mathcal{M}^1 (\mathrm{T})$ 中对 $\sigma (\mathcal{M}^1 (\mathrm{T}),\mathcal{C}^\infty (\mathrm{T}))$ 相对紧的子集，则 H 对 $\mathcal{M}^1 (\mathrm{T})$ 的范数有界且是挤压的。（先考虑 $\mathbf{T} = \mathbf{N}$ 的情形，应用 Ch. V, §5 的 Exer. 15。然后考察 T 在无穷处可数、是一列相对紧开集 $(\mathrm{U}_n)$ （满足 $\overline{\mathrm{U}}_n\subset \mathrm{U}_{n + 1}$ ）之并的情形。用反证法证明，可以化归为这样的情形：对每个 $n$ 存在一个定义在 T 上的连续数值函数 $f_{n}$ ，其支集包含在 $\mathrm{U}_{n + 1} - \overline{\mathrm{U}}_n$ 中，满足 $\| f_n\| \leqslant 1$ ，并且存在一列属于 H 的测度 $(\mu_n)$ ，使得 $\mu_{n}(f_{n})\geqslant a > 0$ 对所有 $n$ 成立。于是考虑连续映射 $u:\mathrm{L}^{1}(\mathbf{N})\to \mathcal{C}^{\infty}(\mathrm{T})$

使得 $u((\xi_n)) = \sum_{n=0}^{\infty} \xi_n f_n$ ，并与对 $T = N$ 已证明的结果相矛盾。

通过考虑 $u$ 的转置。最后，当 $T$ 是任意的仿紧局部紧空间时，$T$ 是一族在无穷处可数的局部紧空间 $(T_{\alpha})$ 的拓扑和；对每个 $\alpha$ ，令 $m_{\alpha} = \sup_{\mu \in H} |\mu|(T_{\alpha})$ ；用反证法并利用前一种情形证明，必然有 $m_{\alpha} = 0$ ，除对可数无穷多个指标 $\alpha$ 外。）

**c)** 证明 $b$ ) 的结论对 Ch. IV, §4 的 Exer. 16 h) 中定义的非仿紧局部紧空间不成立。

## 解答

**a)** 范数有界族的淡闭包在 $\mathcal M^1(T)$ 中紧（有界球在 $C_0(T)$ 弱星拓扑下紧，而在该球上淡拓扑相同）。对开集 $T\setminus K$，$\mu\mapsto|\mu|(T\setminus K)$ 为淡下半连续，可写为对支承于该开集的单位范数测试值绝对值的上确界。所以闭包仍满足挤压条件。给 $g\in C^b(T)$，取 $\phi\in\mathcal K(T)$，$0\le\phi\le1$，且 $\phi=1$ 于这样一个 $K$，则 $|\mu(g)-\mu(\phi g)|\le\|g\|_\infty|\mu|(T\setminus K)$ 在闭包上一致小。因此各 $g$ 的评价均在闭包上淡连续，闭包就是所求拓扑下的紧集。

**b)** 相对紧性使每个连续有界测试的评价在 $H$ 上有界。Banach–Steinhaus 给变差范数一致有界（测试可限于 $C_0(T)$）。

当 $T=\mathbb N$，所赋拓扑是 $\ell^1$ 的弱拓扑。由 Eberlein–Šmulian 定理和 $\ell^1$ 的 Schur 性质，弱紧集范数紧，故尾部和一致趋于零。

若 $T$ 是 $\sigma$ 紧局部紧空间而 $H$ 不挤压，可取 $a>0$、$\mu_n\in H$ 及紧支承连续 $f_n$，两两不交且局部有限地支承，满足 $\|f_n\|_\infty\le1$、$|\mu_n(f_n)|\ge a$。具体地，取紧集递增穷尽且内部覆盖 $T$，在第 $n$ 步把前面各支集及第 $n$ 个穷尽集纳入一个紧集，选测度在这个紧集外有变差至少 $2a$，再在它的开补集内选测试函数；变差的开集上确界刻画保证可选。令
$$
u:\ell^\infty(\mathbb N)\to C^b(T),\qquad u(\xi)=\sum_n \xi_n f_n.
$$
此和给出范数至多为一的算子。其转置在测度上是 $\mu\mapsto(\mu(f_n))_n\in\ell^1$，因为支承不交。该转置对两个所论弱拓扑连续，故把 $H$ 映为弱相对紧族；但第 $n$ 个坐标对 $\mu_n$ 不小于 $a$，与 $\ell^1$ 结论矛盾。题给定义域 $\ell^1$ 应换为 $\ell^\infty$，使转置检测所有有界序列。

最后令 $T=\coprod_\alpha T_\alpha$ 为 $\sigma$ 紧开闭分量的拓扑和。对任意 $a>0$，若无穷多个不同的 $T_\alpha$ 有 $\sup_{\mu\in H}|\mu|(T_\alpha)>2a$，便在其中选不同分量，以及 $\mu_n,f_n$ 如上。因为分量开闭且每个点有邻域只遇一个分量，相同转置给出矛盾。因此只有可数个分量上有正的上确界。其合并为开闭的 $\sigma$ 紧空间，$H$ 的所有测度都支承于其中（另一些分量的有限并覆盖任一补集紧子集，故其变差为零）。限制到这开闭子空间仍相对紧，因为其有界连续函数可由零延拓。于是归结到前一种情形。

**c)** 在 IV §4 习题 16(h) 的空间 $Z$ 中记 $x_n=(\omega,n)$。每个 $g\in C^b(Z)$ 都延拓到缺点 $(\omega,+\infty)$，故 $\mu_n=\varepsilon_{x_n}-\varepsilon_{x_{n+1}}$ 对所有这些测试趋于零。因此 $\{0,\mu_n:n\ge0\}$ 紧。可是任一紧集只含有限多个 $x_n$，故这个族在任何紧集外仍可有变差 $2$。

---
