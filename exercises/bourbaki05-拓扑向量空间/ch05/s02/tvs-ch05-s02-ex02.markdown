## 题面

**a)** 设 $\mathrm{E}_1, \mathrm{E}_2$ 是两个希尔伯特空间，其希尔伯特维数分别是两个基数 $m$ 与 $n$，满足 $m < n \leqslant m^{\aleph_{0}}$。设 $\mathrm{E} = \mathrm{E}_1 \oplus \mathrm{E}_2$ 是 $\mathrm{E}_1, \mathrm{E}_2$ 的希尔伯特和，并设 $(b_\lambda)_{\lambda \in L}$ 是 $\mathrm{E}_2$ 的一个标准正交基。证明：存在一个代数无关系 $(a_\lambda)_{\lambda \in L}$（在 $\mathrm{E}_1$ 中；cf. 习题 1, c)）；设 $H$ 是 $E$ 的由族 $(a_\lambda + b_\lambda)_{\lambda \in L}$（代数地）生成的子空间。证明 $\overline{H}$ 的希尔伯特维数等于 $H$（注意从 $H$ 到 $\mathrm{E}_2$ 上的正交投影是处处稠密的，并利用习题 1, a)）。若 $S$ 是 $H$ 的一个标准正交子集，证明 $S \cap E_2 = \varnothing$；并由此推出 $\operatorname{Card}(S) \leqslant m$（注意 $E_1$ 的一个标准正交基的每个元素都与 $S$ 的每个元素正交，至多除去一个可数无穷子集）。

**b)** 设 $E_{3}$ 是希尔伯特维数为 $p \geqslant n$ 的希尔伯特空间，并设 F 是希尔伯特和 $E \oplus E_{3}$。设 G 是 F 的子空间 $H + E_{3}$。证明 $\overline{G}$ 的希尔伯特维数是 p。若 T 是 G 的一个标准正交子集，证明 $T \cap (E_{2} + E_{3}) \subset E_{3}$；并推出 T 到 $E_{2}$ 上的正交投影的基数至多是 m（按 a) 的方式论证）。由此得出结论：G 没有标准正交基，方法是注意从 G 到 $E_{2}$ 上的正交投影在 $E_{2}$ 中处处稠密。

## 解答

**a)** 由前题 $\dim_{\rm alg}E_1\ge m^{\aleph_0}\ge n$，可选 $(a_\lambda)$。生成向量彼此线性无关，故 $\dim_{\rm alg}H=n$；向 $E_2$ 的正交投影包含所有基向量，故像稠密。于是 $\overline H$ 的拓扑密度至少 $n$，而全空间 $E$ 的 Hilbert 维数为 $n$，由前题得 $\dim_{\rm Hilb}\overline H=n$。任一 $0\ne h\in H$ 的 $E_1$ 分量非零，否则由 $(a_\lambda)$ 独立知其系数全零。因此 $S$ 的每个向量与 $E_1$ 某基向量内积非零。每个固定基向量最多与 $S$ 可数多项内积非零，由 Bessel 不等式得，故 $|S|\le m$。

**b)** $\overline G=\overline H\oplus E_3$，维数为 $p$。若 $t\in T$ 的 $E_1$ 分量为零，由 a) 关于 $H$ 的性质知其 $H$ 分量为零，所以 $t\in E_3$。其余向量仍可按 $E_1$ 基向量覆盖成 $m$ 个可数集，故 $E_2$ 投影的非零元素至多 $m$ 个。若 $T$ 完全，其投影的闭线性张成须包含 $G$ 的 $E_2$ 投影的闭包，即 $E_2$。但至多 $m<n$ 个向量不可能生成这个 Hilbert 维数，矛盾。

---
