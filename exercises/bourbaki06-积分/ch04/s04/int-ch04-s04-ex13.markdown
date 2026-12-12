## 题面

**a)** 设 X 是局部紧空间，$\Gamma$ 是由相对紧的集组成的 X 拓扑的一个基。设 $\mathcal{U}$ 是与 X 的拓扑相容的一个一致结构，$\mathfrak{S}$ 是该结构的一个邻域基本系。设 $M \mapsto \lambda(M)$ 是一个有限数值函数 $\geqslant 0$（定义在 $\Gamma$ 上）。对每个紧集 $K \subset X$ 与每个邻域 $V \in \mathfrak{S}$，设 $\alpha_V(K)$ 是数 $\sum_{i} \lambda(U_i)$

对 K 的所有有限覆盖 $(\mathrm{U}_{i})$（由 $\Gamma$ 中关于 V 为细小的集组成）；假设当 V 取遍 S 时，$\alpha(\mathrm{K})$（诸数 $\alpha_{\mathrm{V}}(\mathrm{K})$ 的上确界）有限。试证：存在 X 上的一个测度 $\mu$（且仅一个），使得对每个紧集 K 有 $\mu(\mathrm{K}) = \alpha(\mathrm{K})$（利用定理 5）。

**b)** 设 $\Psi$ 是 $X$ 的 Borel 子集所成之集，$\alpha$ 是 $\Psi$ 到 $[0, +\infty]$ 中的一个映射，满足下列条件：

**(i)** 若 $\mathrm{B}_1, \mathrm{B}_2$ 是 $X$ 的两个不交的 Borel 子集，则 $\alpha(\mathrm{B}_1 \cup \mathrm{B}_2) = \alpha(\mathrm{B}_1) + \alpha(\mathrm{B}_2)$。

**(ii)** 若 $B$ 是 $X$ 的一个紧子集，则 $\alpha(B) < +\infty$。

**(iii)** 若 $\mathbf{B}$ 是 $\mathbf{X}$ 的一个 Borel 子集，则 $\alpha(\mathbf{B}) = \inf \alpha(\mathbf{U})$，其中 $\mathbf{U}$ 取遍 $\mathbf{X}$ 中包含 $\mathbf{B}$ 的开子集所成之集。

那么，存在一个且仅一个 X 上的正测度 $\mu$，使得对 X 的每个可被一列紧集覆盖的 Borel 子集 B 有 $\alpha(B) = \mu^{*}(B)$。c) 对每个 $B \in \Phi$，若 B 可被一列紧集覆盖则令 $\alpha(B) = 0$，在相反情形令 $\alpha(B) = +\infty$。这时 $b$ 的条件 (i)、(ii)、(iii) 满足。我们有 $\mu = 0$，因此若 B 不能被一列紧集覆盖，则 $\alpha(B) \neq \mu^{*}(B)$。

## 解答

**a)** $\alpha_V(K)$ 应为这些有限覆盖成本和的下确界。$\alpha_V$ 非负、单调、次可加，且 $V$ 缩小时数值增大。令 $V$ 沿围域基本系缩小，得到同样单调、次可加的 $\alpha$。对不交紧集 $K,L$，可取对称围域 $W$，使没有 $W$-细小集同时遇到 $K,L$（归因于两个紧集的一致分离）。对每个更小的 $V$，把任一 $K\cup L$ 的覆盖分按其所遇到的两个紧集，得 $\alpha_V(K\cup L)\ge\alpha_V(K)+\alpha_V(L)$。取递增极限，与次可加性合并，得到不交紧集的可加性。

还须验证定理 5 的紧集外逼近条件。固定紧集 $K$、$\varepsilon>0$ 以及它的紧邻域 $L$。若无开邻域 $O$ 使其中所有紧集 $N$ 都满足 $\alpha(N)\le\alpha(K)+\varepsilon$，可如此递归构造 $L$ 中两两不交的紧集 $M_j$，且 $\alpha(M_j)>\varepsilon/2$。已选有限多项，取 $K$ 的开邻域 $O\subset\operatorname{int}L$ 避开它们；所选各项会与 $K$ 不交。由假设取 $N\subset O$ 紧且 $\alpha(N)>\alpha(K)+\varepsilon$，再选 $V$ 使 $\alpha_V(N)>\alpha(K)+\varepsilon$。取一个 $K$ 的 $V$-细小有限基覆盖，总成本不超过 $\alpha(K)+\varepsilon/2$，其并 $U$ 开。$M=N\setminus U$ 紧且避开 $K$。将该覆盖与 $M$ 的任一覆盖相加即覆盖 $N$，所以 $\alpha_V(M)>\varepsilon/2$，可取为新项。于是 $\alpha(L)$ 由有限不交并的可加性至少为任意多个 $\varepsilon/2$ 之和，违背其有限性。外逼近成立。其余定理 5 的集族条件对全体紧集显然成立，故存在唯一所求正测度。

**b)** 由 (i) 单调，且对紧 $K$ 可用 (iii) 取 $U\supset K$ 使 $\alpha(U)\le\alpha(K)+\varepsilon$，所以 $\alpha$ 在紧集上的限制满足定理 5，唯一决定正测度 $\mu$。对相对紧开集 $U$，把它从紧集 $\bar U$ 中减去，有限可加性和两个紧集上的一致性给 $\alpha(U)=\mu(\bar U)-\mu(\bar U\setminus U)=\mu(U)$。用外开逼近，可得对一切相对紧 Borel 集 $B$ 有 $\alpha(B)=\mu^*(B)$，因为可将逼近开集与包含 $\bar B$ 的相对紧开邻域相交。

但题面仅要求有限可加，不能延伸到所有可由一列紧集覆盖的集合。取离散的 $X=\mathbb N$，令 $\alpha(A)$ 在 $A$ 属于一个固定自由超滤子时为一，否则为零。它有限可加，有限集值零，且 (iii) 自动成立，因为所有子集开。唯一能匹配紧集值的测度是零测度，但 $\alpha(\mathbb N)=1$。若将 (i) 补成可数可加，或对紧集可数覆盖的 Borel 集补充从下连续性，则所述结论成立：对 $B$ 取递增紧集列 $K_n$ 使其并包含 $B$，对 $B\cap K_n$ 已有等式，再由两侧从下连续得 $\alpha(B)=\lim_n\alpha(B\cap K_n)=\mu^*(B)$。

**c)** 可由可数个紧集覆盖的性质，对可数并成立当且仅当每一项成立。因此定义的 $\alpha$ 甚至对不交可数并可加，且紧集值零。若 $B$ 可被紧集列覆盖，为每个紧集取相对紧开邻域，它们的并是一个仍可由紧集列覆盖的开邻域，所以外逼近下确界为零。若 $B$ 不可如此覆盖，其任一开上集也不可，下确界为无穷。故 (i)–(iii) 均成立，紧集值确定的测度为零，遂得到所说差异。

---
