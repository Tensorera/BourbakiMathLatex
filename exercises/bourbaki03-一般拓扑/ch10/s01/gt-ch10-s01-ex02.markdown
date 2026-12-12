## 题面

设 X 是一个集，Y 是一个含多于一个点的豪斯多夫一致空间，$\mathfrak{S}_1, \mathfrak{S}_2$ 是 X 的子集所成的两个集，它们满足第 2 号的条件 $(\mathrm{F}_{\mathrm{I}}^{\prime}), (\mathrm{F}_{\mathrm{II}}^{\prime})$ 。证明若 $\mathfrak{S}_1 \subset \mathfrak{S}_2$ 且 $\mathfrak{S}_1 \neq \mathfrak{S}_2$ ，则 $\mathfrak{S}_1$ -收敛的一致结构严格粗于 $\mathfrak{S}_2$ -收敛的一致结构。特别地：

(i) 若 X 是非紧的豪斯多夫拓扑空间，则紧收敛的一致结构严格粗于一致收敛的一致结构。

(ii) 若 X 是具有无限紧子集的豪斯多夫拓扑空间（参见第 I 章，§ 9，习题 4），则逐点收敛的一致结构严格粗于紧收敛的一致结构。

## 解答

由包含关系，\(\mathfrak S_2\)-收敛一致结构至少一样细。取 \(A\in\mathfrak S_2\setminus\mathfrak S_1\)，并取 \(y\ne z\) 以及某伴随 \(V\) 使 \((y,z)\notin V\)。对任意由 \(\mathfrak S_1\) 构成的基本伴随，它只在若干集合的并 \(B\in\mathfrak S_1\) 上加条件。由于 \(\mathfrak S_1\) 对取子集封闭，\(A\setminus B\ne\varnothing\)。取两个函数都等于 \(y\)，只令第二个函数在 \(A\setminus B\) 的某一点变为 \(z\)。它们满足给定基本伴随，但不属于 \(W(A,V)\)，故严格更细。

紧收敛用的是全部包含在紧集中的子集，它们对有限并和取子集封闭。若 \(X\) 非紧，这族不含 \(X\)，因而严格弱于一致收敛。逐点收敛对应有限子集族。当有无限紧子集时，该子集属于紧收敛族，从而紧收敛又严格强于逐点收敛。

---
