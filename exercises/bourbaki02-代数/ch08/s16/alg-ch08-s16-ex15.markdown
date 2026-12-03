## 题面

\*a) 设 A 是一个正则整环（AC, X, §4, n° 2, 第 55 页），K 是它的分式域。同态 $r_{\mathrm{K / A}}: \mathrm{Br(A)} \to \mathrm{Br(K)}$ 是单射（VIII, 第 271 页，习题 11）。\*

b) 证明环 $A = \mathbf{Q}[X, Y]/(X^{2} + Y^{2})$ 是一个整环；设 K 是它的分式域。设 H 是 Q 上 $(-1, 0, -1)$ 型的四元数代数，它是一个体（参看 III, §2, No. 5, 第 445 页）。证明以下 Azumaya

A-代数 $\mathrm{H}_{(\mathrm{A})}$ 在 $\mathrm{Br}(\mathrm{A})$ 中的类不为零，但 $\mathrm{H}_{(\mathrm{K})}$ 同构于 $\mathbf{M}_{2}(\mathrm{K})$，从而同态 $r_{K/A}$ 不是单射（注意 K 包含一个平方为 -1 的元素）。

## 解答

a) 若一个 Azumaya $A$-代数 $S$ 的分式域类为零，则 $S_K=\operatorname{End}_K(V)$。依 §14 习题 11(c)，把 $S$ 视为该自同态环内的极大 $A$-序，取非零 $x\in V$，格 $M=Sx$ 的自同态环包含 $S$，极大性给等号。由同题 d) 可换为其双对偶格，正则性配合 $S$ 为 Azumaya 给出该格投射。因其正秩而忠实，习题 12(b) 得 $[S]=0$。这就证明核为零。

b) 在 $\mathbf Q(Y)[X]$ 中 $X^2+Y^2$ 不可约，因为其根须使 $-1$ 成为 $\mathbf Q(Y)$ 中的平方；这不可能，例如 $\mathbf Q(Y)$ 可有序。Gauss 引理给出 $\mathbf Q[X,Y]$ 中不可约，在唯一分解整环中生成素理想，故 $A$ 为整环。经过 $X=Y=0$ 的特化，$H_A$ 的类回到四元数除代数 $H$ 的非零类，所以 $[H_A]\ne0$。在 $K$ 中 $i_0=X/Y$ 平方为 $-1$。例如将两个平方为 $-1$ 的反交换生成元分别映到 $\operatorname{diag}(i_0,-i_0)$ 和 $\left(\begin{smallmatrix}0&1\\-1&0\end{smallmatrix}\right)$，得到同阶的矩阵代数同构。于是分式域像为零。

---
