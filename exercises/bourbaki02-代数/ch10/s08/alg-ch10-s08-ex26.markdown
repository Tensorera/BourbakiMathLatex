## 题面

设 A 为一个增广 $k$ -代数（X，第 196 页，习题 27）；假设存在一个同态 $\rho: \mathrm{A} \to \mathrm{A}^e$ ，它满足 X，第 196 页，习题 27，c) 的条件。证明 $\mathrm{da}_k(\mathbf{A}) = \mathrm{dp}_\mathbf{A}(k)$ ；此外若 $k$ 是一个域，则 $\mathrm{da}_k(\mathbf{A}) = \mathrm{dp}_\mathbf{A}(k) = \mathrm{dh}(\mathbf{A}) = \mathrm{dh}(\mathbf{A}^\circ)$ 。（利用第 196 页习题 27 的 b) 和 c)，以及第 196 页习题 26 的 e)。）特别地，若 V 是一个非零 $k$ -向量空间，我们有 $\mathrm{dh}\,\mathbf{T}_k(\mathbf{V}) = 1$ 。

## 解答

记 $\epsilon:A\to k$ 为增广，$\mathfrak a=\ker\epsilon$，并采用所引第 196 页习题 27 的假设，$A$ 在 $k$ 上投射。由 $\rho$ 的两个条件，$A^e$ 经 $\rho$ 是投射右 $A$-模，并且自然映射
$$
A^e\otimes_{A,\rho}k
= A^e/A^e\rho(\mathfrak a)\xrightarrow{\;\sim\;}A
$$
由乘法诱导。对 $k$ 的投射 $A$-分解施以 $A^e\otimes_{A,\rho}-$，得到 $A$ 的投射双模分解，故 $\operatorname{da}_k A\le\operatorname{dp}_A k$。

反之，设 $P_\bullet\to A$ 是投射双模分解。限制到通常的右 $A$-作用，各项投射（$A$ 在 $k$ 上投射），而 $A$ 也是投射右模，故该增广分解在右 $A$ 模范畴中逐级分裂。施以 $-\otimes_A k$ 得 $k$ 的正合左 $A$-分解。每个 $P_i\otimes_A k$ 都是自由左模的直和项，因为 $A^e\otimes_A k\simeq A$，这里张量使用通常右作用而非 $\rho$。故 $\operatorname{dp}_A k\le\operatorname{da}_k A$，得第一个等式。

若 $k$ 是域，则习题 25(f) 以及全局维数的定义给出
$$
\operatorname{dp}_A k\le\operatorname{dh}(A)\le\operatorname{da}_k A
=\operatorname{dp}_A k,\qquad
\operatorname{dh}(A^\circ)\le\operatorname{da}_k A.
$$
若左平凡模 $k$ 有逐项有限生成投射的分解，则右侧等式也成立。事实上，该分解的每个合冲模都是有限表示的。若 $m=\operatorname{dpl}_A k$ 有限，由习题 7，第 $m$ 个合冲模平坦，故作为有限表示平坦模，它是投射的，得到 $\operatorname{dp}_A k\le m$。若平坦维数为无限，则投射维数也无限。因此在两种情况下都有
$$
\operatorname{dp}_A k=\operatorname{dpl}_A k\le\operatorname{td}(A)
=\operatorname{td}(A^\circ)\le\operatorname{dh}(A^\circ).
$$
代数维数至多 $1$ 时，两侧全局维数为零都等价于 $A$ 半单，因此上述两个上界已给出右侧等式。若反代数也满足相应的诱导假设，应用同一证明同样得到右侧等式。有 $k$-线性反自同构时，两侧全局维数也直接相等，例如题目所引的群代数、李代数包络代数及张量代数。

一般的 $\rho$ 还给出右平凡模的一个分解。令 $\beta=(\epsilon\otimes\operatorname{id})\rho:A\to A^\circ$。若 $P_\bullet$ 是左平凡模的投射分解，则 $A^\circ\otimes_{A,\beta}P_\bullet$ 是右平凡模的投射分解。确实，它是先诱导到 $A^e$、再从左边施以 $k\otimes_A-$ 的结果；诱导分解限制到通常左 $A$ 作用后逐级分裂，因为它分解的是自由左模 $A$。由此直接得到 $\operatorname{dp}_{A^\circ}k\le\operatorname{dp}_A k$。在任意 $\rho$ 的原始假设下，$\operatorname{dh}(A^\circ)\ge\operatorname{dp}_A k$ 仍待证明。

最后，若 $A=T_k(V)$ 且 $V\ne0$，习题 25(c) 给出 $\operatorname{da}_k A=1$；也可直接用左增广理想自由基 $V$ 得 $\operatorname{dp}_A k\le1$，再取一个非零泛函 $V\to k$ 得非零的一次增广上同调。故 $\operatorname{dh}(T_k(V))=1$。

---
