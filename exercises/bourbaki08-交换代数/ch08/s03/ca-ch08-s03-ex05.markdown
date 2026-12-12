## 题面

**第 5 题**

令 $\rho: \mathbf{A} \to \mathbf{B}$ 为完备诺特局部环的局部同态，且满足 $[\kappa(\mathbf{B}): \kappa(\mathbf{A})] < \infty$。置 $n = \dim(\mathbf{B}/\mathfrak{m}_{\mathbf{A}}\mathbf{B})$；证明存在局部 A-同态 $u: \mathbf{A}[[\mathbf{T}_1, ..., \mathbf{T}_n]] \to \mathbf{B}$，使 B 成为 $\mathbf{A}[[\mathbf{T}_1, ..., \mathbf{T}_n]]$-有限代数。（将 $\mathbf{B}/\mathfrak{m}_{\mathbf{A}}\mathbf{B}$ 的一个极大正则序列提升到 B 中，并使用 III, § 3, 习题 18。）

## 解答

在纤维 $B/\mathfrak m_AB$ 取一组 $n$ 个参数（原书为极大割序列，未必正则），将其提升为 $b_i\in\mathfrak m_B$。则 $J=\mathfrak m_AB+(b_1,\ldots,b_n)$ 是 $\mathfrak m_B$-准素，且 $B/J$ 作为 Artin 局部环具有剩余域 $\kappa(B)$，所以对 $\kappa(A)$ 有限维。赋 $T_i\mapsto b_i$，由完备性得到局部 $A$-同态 $R=A[[\mathbf T]]\to B$，其 $\mathfrak m_R$ 的扩张即 $J$。

取一组 $B/J$ 的 $\kappa(A)$-生成元并提升成 $y_1,\ldots,y_s$。从模 $J$ 的展开起，若误差在 $J^r=\mathfrak m_R^r B$，可将其中的 $B$ 系数再模 $J$ 展开，得到在 $\mathfrak m_R^r$ 次的修正，使新误差落到 $J^{r+1}$。在完备的 $R$ 中各修正系数收敛，在分离的 $B$ 中误差趋零（$J$ 为定义理想）。故每个 $B$ 元素都为 $\sum r_i y_i$，$B$ 是有限 $R$-模。

---
