## 题面

**第 5 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

设 $(\mathfrak{g},\mathfrak{h})$ 是一个分裂半单李代数，且 $(X_{\alpha})_{\alpha\in\mathbb{R}}$ 是满足引理 2 条件的元素族。令 B 为 R 的一个基。$H_{\alpha}$（$\alpha\in B$）和 $X_{\alpha}$（$\alpha\in R$）构成向量空间 g 的一个基。证明相对于此基（《代数》第 IX 章，§2），g 的 Killing 型的判别式是一个有理数，与 h、B 和 $X_{\alpha}$ 的选择无关。¹⁰ 推出，如果 $n=\dim g$，则 $\bigwedge^{n}g$ 中由 $H_{\alpha}$（$\alpha\in B$）和 $X_{\alpha}$（$\alpha\in R$）的外积定义的元素，除差一个符号外，与 h、B 和 $X_{\alpha}$ 的选择无关。

**原书注 10** 关于这个判别式的显式计算，参见：T. A. SPRINGER 和 R. STEINBERG，《共轭类》（第 4.8 节），《代数群及相关有限群研讨会》，数学讲义 131，Springer-Verlag（1970）。

## 解答

按 Cartan 和正负根对分块，Killing Gram 矩阵等于 Cartan 块
$$
\biggl(\sum_{\beta\in R}\beta(H_\alpha)\beta(H_{\alpha'})\biggr)_{\alpha,\alpha'\in B}
$$
与每对根的 $\begin{pmatrix}0&-K(H_\beta,H_\beta)/2\\-K(H_\beta,H_\beta)/2&0\end{pmatrix}$ 的正交直和。各 Cartan 数为整数，故判别式为非零有理数；它与根向量缩放无关，因为相对根的归一化倍数之积必一。更换简单根基可由 Weyl 群运输（并重新排列）；保持整个根系和上述整数值，故判别式不变。不同分裂 Cartan 过到代数闭域共轭，自同构保持 Killing 型及根和余根的对应，故所得同一有理判别式不变。于是任一两个相应的体积元之比 $d\in k^\times$ 满足 $d^2=1$（Gram 行列式变为 $d^2$ 倍），故只差符号。

---
