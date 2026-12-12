## 题面

**第 6 题**

设 G 是一个连通紧李群，T 是 G 的极大环面，$\mathfrak{g}$（分别为 $\mathfrak{t}$）是 G（分别为 T）的李代数，且 $i : \mathfrak{t} \to \mathfrak{g}$ 是典则嵌入。证明映射 $^{t}i : \mathfrak{g}^{*} \to \mathfrak{t}^{*}$ 通过取商诱导出从 $\mathfrak{g}^{*}/G$ 到 $\mathfrak{t}^{*}/W_{G}(T)$ 的一个同胚。

## 解答

题面若按字面从全部 \(\mathfrak g^*\) 作线性限制 \(i^t\)，映射不能通过 \(G\)-取商。以 \(G=\mathrm{SU}(2)\) 为例，用不变内积识别对偶，\(\operatorname{diag}(i,-i)\) 与 \(\begin{pmatrix}0&i\\i&0\end{pmatrix}\) 在 \(G\) 下共轭，但投影到对角 Cartan 子代数后一个非零、另一个为零，故对应限制不在同一 Weyl 轨道。

正确的典范同胚如下。用 \(G\)-不变内积取 \(i^t\) 在 \(\mathfrak t^\perp\) 的湮灭子中的逆，这将 \(\mathfrak t^*\) 嵌入 \(\mathfrak g^*\)。每个伴随轨道与 \(\mathfrak t\) 相交，且交集为一个 Weyl 轨道（本节命题 6）；通过内积同样适用于余伴随轨道。因此嵌入诱导连续双射 \(\mathfrak t^*/W\to\mathfrak g^*/G\)。它是严格的真映射，因为范数由群保持、嵌入保范数，故紧集逆像为某个闭球的闭子集在紧群商下的像。于是是同胚。其逆可先把余伴随轨道代表移至上述嵌入的子空间，再作 \(i^t\) 限制。

---
