## 题面

**第 3 题**

令 A 为维数为 1 的整环，令 $\mathfrak{p}_0 \subset \mathfrak{p}_1 \subset \mathfrak{p}_2$ 为 A[X] 的三个不同的非零素理想。证明有 $\mathfrak{p}_0 \cap \mathbf{A} = \{0\}$，$\mathfrak{p}_1 = (\mathfrak{p}_1 \cap \mathbf{A})\cdot\mathrm{A}{[}X{]}$，并且 $\mathfrak{p}_2$ 是 A[X] 的极大理想。

## 解答

写 $\mathfrak q_i=\mathfrak p_i\cap A$。它们形成不降链；因 $A$ 是一维整环，非零的 $\mathfrak q_i$ 全部相同，且是某个极大理想 $\mathfrak m$。收缩为零的非零素理想局部化后是 $K[X]$ 的非零素理想，彼此不可比。因此给定链中至多第一项收缩为零。另一方面，收缩为 $\mathfrak m$ 的素理想都包含 $\mathfrak m A[X]$，且在商 $(A/\mathfrak m)[X]$ 中构成素理想链，至多两项。这迫使恰有 $\mathfrak q_0=0$，而另两项收缩为 $\mathfrak m$。后两项在剩余多项式环的严格链必从零到极大理想，故 $\mathfrak p_1=\mathfrak m A[X]$，$\mathfrak p_2$ 极大。

---
