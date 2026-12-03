## 题面

¶ 设 $(F, s)$ 是一个阿廷（结合）凯莱 K-代数，$\mathfrak{r}$ 是它的根。a) 证明我们有 $x^{2} = 0$ 与 $s(x) = -x$（对每个 $x \in \mathfrak{r}$）；代数 $\overline{\mathrm{F}} = \mathrm{F} / \mathfrak{r}$ 是凯莱的且同构于习题 3 中描述的代数之一。

b) 证明：若 $\overline{F}$ 是 K 上的一个四元数代数，则 $\mathfrak{r}$ 约化为 0（注意我们有 $(ab - ba)x = 0$（对 $a, b \in F, x \in \mathfrak{r}$））。

c) 设 $\overline{F}$ 是交换的。证明 $\mathfrak{r}^{3}$ 约化为 0，但 $\mathfrak{r}^{2}$ 未必如此。

d) 设 $\overline{F}$ 是交换的且 $\mathfrak{r}^{2}$ 约化为 0。证明存在一个 $\overline{F}$ -模 V，使得 F 同构于 $\overline{F} \oplus V$，且它被赋予使 $(\lambda, v)(\mu, w) = (\lambda \mu, \lambda w + s(\mu) v)$ 成立的 K-代数结构。（在习题 3, c) 的情形 $\alpha$ ) 至 $\gamma$ ) 中，用 VIII, 第 245 页，推论 1。在情形 $\delta$ ) 中，选取 $(e_{i})_{i \in I}$，它是 $\overline{F}$ 在 K 上的一个 p-基，并对每个 $i \in I$，选取一个元素 $f_{i}$（属于 F）提升 $e_{i}$，然后证明由 $(f_{i})$ 生成的 F 的子代数同构于 $\overline{F}$。

## 解答

a) 根是 $s$ 稳定的幂零理想。对 $x$ 在根中，$x+s(x)$ 与 $xs(x)$ 都既在根又是标量，故为零，得到 $s(x)=-x$ 与 $x^2=0$。凯莱结构下沉到半单商，由习题 3 分类。

b) 对 $x\in\mathfrak r$，展开 $N(a+x)$ 得 $xs(a)=ax$，相应有 $xa=s(a)x$。因此 $(ab)x=x s(ab)=x s(b)s(a)=(ba)x$。若商是四元数代数，其非零交换子生成整个双边理想；在 $\mathfrak r/\mathfrak r^2$ 上商代数良定义地作用，且交换子全零，故该模为零。由根幂零得 $\mathfrak r=0$。

c) 从 $(x+y)^2=0$ 得根中 $xy=-yx$。于是 $x(yz)=-(yz)x$，但又 $(yz)x=x(yz)$（两次交换），故在特征不为二时 $\mathfrak r^3=0$。$\mathfrak r^2$ 可以非零，例如二生成元的外代数，令 $s$ 在正次数部分为负恒等，直接用根中平方为零验证凯莱恒等式。特征二字面结论有反例：$K[x,y,z]/(x^2,y^2,z^2)$ 取 $s=1$，元素平方为标量，故是凯莱代数，但 $xyz\ne0$。

d) 若商为 (α)–(γ)，它是可分代数，平方零扩张可由前文可分子代数提升定理分裂。若为 (δ)，商迹为零，因迹是标量且根中迹为零，全 $F$ 的迹也为零。特征二给 $s=1$，于是 $F$ 交换，且每个提升 $f_i$ 的平方为 $e_i^2\in K$。选 $2$-基 $e_i$；独立的平方自由单项式对应商的基，提升的生成子环也由这些单项式张成（平方可降为标量），故该子环映到商为同构。于是各种情形都有代数截面。取 $V=\mathfrak r$ 作左 $\bar F$-模，因 $\mathfrak r^2=0$ 与 b) 的恒等式 $v\mu=s(\mu)v$，展开乘法即题式。

---
