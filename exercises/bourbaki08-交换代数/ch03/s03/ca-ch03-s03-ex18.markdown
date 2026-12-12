## 题面

**第 18 题** ¶

设 A 为极大理想为 m 的局部环；若 A-模 M 使 M/mM 是剩余域 $k = \mathbf{A} / \mathfrak{m}$ 上的有限秩向量空间，则称 M 为拟有限的。特别地，若 $\mathbf{A}$ 是整环，则 $\mathbf{K}$ 的分式域 $\mathbf{A}$ 是拟有限的 $\mathbf{A}$-模。

**(a)** 证明若 A 是 Noether 环且 M 是拟有限 A-模，则 M 关于 m-进拓扑的 Hausdorff 完备化 $\hat{\mathbf{M}}$ 是有限生成的 $\hat{\mathbf{A}}$-模（使用第 2 节，第 11 节，命题 14 的推论 2）。特别地，若 A 完备且 M 关于 m-进拓扑为 Hausdorff，则 M 是有限生成的 A-模。

**(b)** 设 B 为另一个局部环，n 为其极大理想，$\phi: A \rightarrow B$ 为局部同态，M 为有限生成 B-模。证明若 B 是 Noether 环且 M 是拟有限 A-模，则 M 上的 m-进拓扑和 n-进拓扑相同。（注意 M/mM 是有限长度 B-模，并推出若 b 是 B-模 M/mM 的湮灭子，则 $V(b) = \{n\}$ 在 Spec(B) 中成立，因而 $V(mB + b) = \{n\}$。使用第二章，第 4 节，第 3 节，命题 11 的推论 2 得出结论。）

**(c)** 在 (b) 的假设下，证明若 $M \neq 0$，B/b 是拟有限 A-模（注意 $M \neq nM$，且 M/nM 是 k 上的有限秩向量空间；推出 B/n 在 k 上秩有限）。

## 解答

**(a)** 选 $x_1,\ldots,x_r$ 提升 $M/\mathfrak mM$ 的一组基。每级 $\mathfrak m^n M/\mathfrak m^{n+1}M$ 都由这些提升乘 $\mathfrak m^n$ 中的系数生成，因为任一 $M$ 元可先模 $\mathfrak mM$ 用提升表示。对 $\hat M$ 的任一元素，逐级用 $\sum_i a_{i,n}x_i$（$a_{i,n}\in\mathfrak m^n$）消去所在次数的分量；完成环中各系数级数收敛。极限即将所给元素写为 $\sum_i a_i x_i$，$a_i\in\hat A$。因此 $\hat M$ 有限生成。若 $A$ 完备且 $M$ 分离，则 $M$ 嵌入有限生成 $A$ 模 $\hat M$，由 $A$ Noether，$M$ 也有限生成。

**(b)** $M/\mathfrak mM$ 是有限维 $k$ 空间，故作为 $B$ 模有有限长度。若 $M=0$ 结论显然。若 $M\ne0$，由 $\mathfrak mB\subseteq\mathfrak n$ 与 Nakayama，此商非零。作为局部环 $B$ 上的有限长度模，其每个简单因子都被 $\mathfrak n$ 零化，所以某幂 $\mathfrak n^d$ 零化整个商，即 $\mathfrak n^dM\subseteq\mathfrak mM$。迭代得 $\mathfrak n^{dj}M\subseteq\mathfrak m^jM\subseteq\mathfrak n^jM$，两拓扑等价。

**(c)** 令 $\mathfrak b=\operatorname{Ann}_B(M/\mathfrak mM)$。$B/\mathfrak b$ 忠实作用于这个有限维 $k$ 空间，嵌入其有限维的 $k$-线性自同态空间。且 $\mathfrak mB\subseteq\mathfrak b$，故 $B/\mathfrak b$ 是有限维 $k$ 空间，特别为拟有限 $A$ 模。其域商 $B/\mathfrak n$ 也在 $k$ 上有限维。

---
