## 题面

采用 exerc. 14 的记号，设 E''' 是 $E'' = \ell^{\infty}(A)$ 的对偶。

**a)** 设 $e_{\alpha}$ （$\alpha \in A$ ）是 $E''$ 中满足 $e_{\alpha}(\beta) = \delta_{\alpha \beta}$ （Kronecker 符号）的元素。设 $(\mathbf{K}_n)$ 是 $A$ 的有限子集的一个序列，两两不相交，并设 $(x_n''')$ 是 $E'''$ 中的点的一个序列。证明：存在一个严格递增的无穷整数序列 $(n_k)$ （$>0$ ），使得若令 $B = \bigcup_k K_{n_k}$ ，则元素 $y_n' = (x_n'''(\alpha))_{\alpha \in B}$ 属于 $\ell^1(B)$ 。（设 $\delta$ 是任意一个 $>0$ 的数，并设 $(\mathrm{J}_m)_{m \in \mathbb{N}}$ 是 $\mathbf{N}$ 分成有限集的一个分割。用反证法证明：若 $x''' \in E'''$ ，则存在一个整数 $m$ ，使得 $|\langle x'', x''' \rangle| \leqslant \delta$ 对所有满足下列条件的 $x'' \in E''$ 成立：$\| x'' \| \leqslant 1$ 且 $x''(\alpha) = 0$ ，只要指标 $\alpha$ 不属于集 $\bigcup_{n \in J_m} K_n$ 。以适当的方式相继对 $x_1'', x_2'', ...$ 应用这一结果。）

**b)** 由 $a$ 以及 exerc. 15, a) 推出：若 $(x_{n}^{\prime \prime \prime})$ 是 $\mathrm{E}'''$ 中对于拓扑 $\sigma (\mathrm{E}''',\mathrm{E}'')$ 收敛于 0 的一个序列，且 $\tilde{x}_n^{\prime \prime \prime}$ 是 $x_{n}^{\prime \prime \prime}$ 在 $\mathrm{E}''$ 的强闭子空间 E 上的限制，则 $\lim_{n\to \infty}\| \tilde{x}_n^{\prime \prime \prime}\| = 0$ （在 $\mathrm{E}'$ 中）。

**c)** 由 b) 推出：$E''$ 的强闭子空间 E 对于强拓扑没有拓扑补。（限于 A = N 的情形，设 $(e_{n}')$ 是 E 上的连续线性型的一个序列，满足 $\langle x, e_{n}' \rangle = x(n)$ 对所有 $x \in E$ ；证明序列 $(e_{n}')$ 对于 $\sigma(\mathrm{E}', \mathrm{E})$ 趋于 0，但 $e_{n}'$ 不能扩张为连续线性型 $x_{n}'''$ （$E''$ 上的），使得序列 $(x_{n}'''')$ 对于 $\sigma(\mathrm{E}'''', \mathrm{E}'')$ 趋于 0。）

## 解答

**(a)** 记 $\phi_n=x_n'''$。对任意有限 $F\subset A$，以相位向量检验 $\phi_n$ 得 $\sum_{\alpha\in F}|\phi_n(e_\alpha)|\le\|\phi_n\|$，故其原子族在整个 $A$ 上已属于 $\ell^1(A)$。为供 (b) 使用，还需按提示作更强的选取：使每个 $\phi_n$ 在 $\ell^\infty(B)$ 上恰是该原子族的求和泛函。令 $s_n$ 为 $\phi_n$ 减去其原子求和泛函，则 $s_n$ 消灭所有有限支集向量。对任意两两不交子集 $C_m\subset A$，有
$$
\sum_m\|s_n|_{\ell^\infty(C_m)}\|\le\|s_n\|.
$$
这是因为对有限组块可分别选近范数的单位向量并调相位，合并后仍位于单位球。因此对无限个候选块，只有有限个的限制范数超过任一给定正数。将无限指标集分成无限多个无限子集，按相应的 $K_j$ 并成块。依次选嵌套无限指标集 $J_k$，使 $s_1,\ldots,s_k$ 在 $\bigcup_{j\in J_k}K_j$ 上的限制范数都不超过 $2^{-k}$。选递增 $n_k\in J_k$。对固定 $n$ 及任意 $k\ge n$，$B$ 中前 $k-1$ 个块的并有限，$s_n$ 在其上消失，其余块包含于 $\bigcup_{j\in J_k}K_j$。于是 $s_n$ 在 $B$ 上的限制范数不超过 $2^{-k}$，令 $k\to\infty$ 即为零，得到加强结论。

**(b)** 设 $\phi_n$ 弱星趋零。其原子族 $a_n$ 逐坐标趋零，其中 $\|\widetilde\phi_n\|=\|a_n\|_1$。若该范数不趋零，则取子列及 $\delta>0$，使 $\|a_n\|_1\ge\delta$。逐次选更后的项，以使此前全部块的并上的质量小于 $\delta/4$；然后取不相交有限块 $K_j$，使所选第 $j$ 项在 $K_j$ 上的质量至少 $\delta/2$。由 (a) 的加强结论，对这些函数和块再选无限子列，令 $B$ 为所选块的并。所有函数限制于 $\ell^\infty(B)$ 后都是原子求和泛函，且它们在 $\ell^1(B)$ 中弱趋零（逐点检验取 $\ell^\infty(B)$ 上任意向量并延零）。由第 15 题 (a)，其 $\ell^1(B)$ 范数趋零，和所选子列各自块上质量至少 $\delta/2$ 矛盾。

**(c)** 取互不相同的 $\alpha_n\in A$。坐标泛函 $e_{\alpha_n}'$ 在 $c_0(A)$ 上点态趋零，但各自范数为一。若存在有界投影 $P:\ell^\infty(A)\to c_0(A)$，则 $e_{\alpha_n}'\circ P$ 是弱星趋零的连续延拓，其限制范数仍恒为一，违反 (b)。所以没有拓扑补。

---
