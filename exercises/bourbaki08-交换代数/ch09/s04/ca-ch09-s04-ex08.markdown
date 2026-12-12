## 题面

**第 8 题**

设 A 是一个整环，K 是其分式域。设 B 是一个环，且 $\varphi: A \to B$ 是使 B 成为忠实平坦 A-模的环同态。假设 B 只有有限多个极小素理想 $\mathfrak{p}_1, \ldots, \mathfrak{p}_n$。对于 $1 \leqslant i \leqslant n$，置 $\mathbf{B}_i = \mathbf{B} / \mathfrak{p}_i$，记 $\mathbf{L}_i$ 为 $\mathbf{B}_i$ 的分式域，并记 L 为各 $\mathbf{L}_i$ 的直积环。最后，记 $\overline{\mathbf{A}}$ 为 A 的整闭包，$\overline{\mathbf{B}}_i$ 为 $\mathbf{B}_i$ 的整闭包。

**a)** 由 $\varphi$ 导出的从 A 到 L 的同态是单射，并且延拓为从 K 到 L 的单射同态 $\psi$。

**b)** 有 $\overline{\mathbf{A}} = \psi^{-1}(\prod_{i=1}^{n} \overline{\mathbf{B}}_i)$。（可以证明：若 $x \in \psi^{-1}(\prod_{i=1}^{n} \overline{\mathbf{B}}_i)$，且 $x'$ 是它在 $\mathbf{K} \otimes_{\mathbf{A}} \mathbf{B}$ 中的像，则存在一个首一多项式 $\mathbf{P}$，其系数在 $\mathbf{B}$ 中，使得 $\mathbf{P}(x')$ 在 $\mathbf{K} \otimes_{\mathbf{A}} \mathbf{B}$ 中是幂零的。）

## 解答

**a)** $\varphi$ 忠实平坦，因而单射，且 $A$ 的非零元在 $B$ 中都是非零因子。非零因子不可能属于极小素理想：该素理想处的局部环非零、零维，其极大理想由幂零元组成。故每个 $A\to B_i$ 已单射，能延拓到 $K\to L_i$，取积得 $\psi$。

**b)** 整元通过各同态仍整，给出一个包含关系。反过来，置 $S=A\setminus0$、$x'=x\otimes1\in S^{-1}B$。对每个 $i$，在 $B_i$ 上取 $\psi_i(x)$ 的首一整方程，再提升系数为 $B$ 中的元素，得多项式 $P_i$。于是 $\prod_i P_i(x')$ 在 $S^{-1}B$ 的各极小素理想中，因而幂零。取此乘积的适当幂，得到 $x'$ 在 $B$ 上的首一整方程。由于 $B$ 平坦，$B\otimes_A A[x]$ 就是 $S^{-1}B$ 中的 $B[x']$，从而是有限 $B$-模。有限生成性沿忠实平坦下降：取一组有限的 $B$-生成元，收集其中所用的 $A[x]$ 中元素，它们张成的 $A$-模在张量后等于全体，故在张量前也等于全体。因此 $x$ 在 $A$ 上整。

---
