## 题面

**第 2 题**

字母 X 表示一个集合。

设 g 是一个自由模李代数；通过 $\sigma: g \to Ug$，将其与它在包络代数 $Ug$ 中的像相识别。令 $U^{+}g$ 为典范同态 $Ug \to K$ 的核。令 i 是从 X 到 g 的映射，使得 $i(X)$ 作为李代数生成 g。

**(a)** 证明 $\mathbf{U}^{+}\mathfrak{g}$ 作为左 Ug-模由 $i(\mathbf{X})$ 生成。

**(b)** 证明以下性质等价：

**(c)** g 是以 i: X → g 为基本族的自由李代数。

**(ii)** 族 $i$ 是左 Ug-模 $\mathbf{U}^{+}\mathfrak{g}$ 的一组基。

（蕴含关系 (i) $\Rightarrow$ (ii) 利用同构 $\mathrm{Ug} \to \mathrm{A}(\mathrm{X})$，由习题 1 (a) 得出。为证明 (ii) $\Rightarrow$ (i)，将习题 1 (b) 应用于同态 $\mathrm{A}(\mathrm{X}) \to \mathrm{Ug}$ 的核，该同态由 $i$ 定义。）

## 解答

**(a)** $i(X)$ 作为李代数生成 $\mathfrak g$，故作为结合代数生成 $U\mathfrak g$（连同单位）。增广映射在每个 $i(x)$ 上为零，因此增广理想由非空单词张成。按末尾因子分组，说明它作为左模由 $i(X)$ 生成。

**(b)** 若 (i) 成立，由自由泛性质，$U\mathfrak g\simeq A(X)$，增广理想的左基由上一题给出。反之，令 $\pi:A(X)\to U\mathfrak g$ 为满射。其核都在 $A^+(X)$ 中，因为增广映射相容。若 $u=\sum_x u_xx$ 在核中，由 (ii) 的基独立性，
$$
0=\sum_x\pi(u_x)i(x)\quad\Longrightarrow\quad \pi(u_x)=0\quad\text{对每个 }x.
$$
于是核满足上一题 (b) 的稳定性，故为零。$A(X)$ 中由 $X$ 生成的李子代数是 $L(X)$，$U\mathfrak g$ 中由 $i(X)$ 生成的李子代数是 $\mathfrak g$（由 PBW 嵌入）。限制 $\pi$ 得到所需自由李代数同构。

---
