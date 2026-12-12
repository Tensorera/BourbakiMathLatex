## 题面

**第 17 题** ¶

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

记 $\mathfrak{s}$ 为李代数 $\mathfrak{sl}(2,k)$。

保留上一个习题的记号。证明，对所有 $n \geq 1$，代数 $\mathrm{U}(\mathfrak{g})$ 有唯一的双边理想 $m_{n}$，使得 $\mathrm{U}(\mathfrak{g}) / \mathfrak{m}_{n}$ 是维数为 $n^{2}$ 的中心单代数（扩张标量以归约到 g = s 的情形，并证明此时 $m_{n}$ 是同态 $\mathrm{U}(\mathfrak{g}) \to \mathrm{End}(\mathrm{V}(n-1))$ 的核）。$\mathrm{U}(\mathfrak{g})$ 的每个有限余维双边理想都形如 $m_{n_{1}} \cap m_{n_{2}} \cap \cdots \cap m_{n_{h}}$，其中 $n_{1}, \ldots, n_{h}$ 互异；其余维为 $n_{1}^{2} + \cdots + n_{h}^{2}$（应用稠密性定理）。$m_{n}$ 是 $\mathrm{U}(\mathfrak{g})$ 中唯一的有限余维极大双边理想。

证明 $m_{2}$（作为双边理想）由元素 $x^{2}-\frac{1}{8}\Phi(x,x)$（$x\in g$）生成，并且商 $\mathrm{U}(\mathfrak{g})/\mathfrak{m}_{2}$ 可与习题 16 的四元数代数 A 认同。

当 g 同构于 s 时，$\mathrm{U}(\mathfrak{g})/\mathfrak{m}_{n}$ 同构于 $\mathbf{M}_{n}(k)$。利用习题 16 g)，证明当 g 不同构于 s 时，$\mathrm{U}(\mathfrak{g})/\mathfrak{m}_{n}$ 同构于 $\mathbf{M}_{n}(k)$ 当且仅当 n 为奇数。$^{9}$

**原书注 9** 可以证明，当 n 为偶数时，$\mathrm{U}(\mathfrak{g})/\mathfrak{m}_{n}$ 同构于 $\mathbf{M}_{n/2}(\mathrm{A})$。

## 解答

先取有限 Galois 分裂域 $k_1/k$（可用上题的至多二次扩张），记 $U_1=U(\mathfrak g)\otimes k_1$。在分裂情形，维数 $n$ 的单模唯一，为 $V(n-1)$，且 $U_1$ 的像是 $\operatorname{End}(V(n-1))$（可用密度定理，或权间矩阵单位）。定义对应核为 $\mathfrak m_{n,1}$。任一有限维商代数 $Q$ 的左正则模，从 $\mathfrak g$ 看由 Weyl 定理半单，故从 $Q$ 看也半单。于是 $Q$ 是有限维半单代数；各块都由某个上述绝对单模给出，因此为互异尺寸 $n_i$ 的全矩阵代数之积。其核是相应 $\mathfrak m_{n_i,1}$ 的交，余维为 $\sum n_i^2$。

Galois 作用保持商维数，故保持每个唯一的 $\mathfrak m_{n,1}$；这些子空间及理想下降为 $U(\mathfrak g)$ 的 $\mathfrak m_n$。相应商扩域后为 $M_n(k_1)$，故在 $k$ 上中心单。任一有限余维理想扩域后具有上述交形式，降回仍是同一交。这也证明唯一性、余维式以及所有有限余维极大双边理想的分类（原题末句“唯一”应理解为整族 $\mathfrak m_n$ 恰为全部）。

由习题 16 的构造，$U(\mathfrak g)\to A$ 满射且令 $x^2=\Phi(x,x)/8$。反向在以该关系取的商中，极化给 $xy+yx=\Phi(x,y)/4$，与 $xy-yx=[x,y]$ 合并可把任何积化为 $k+\mathfrak g$ 里的元素。因此此商至多四维，而 $A$ 已达四维，故同构且核为 $\mathfrak m_2$。

最后 $\mathfrak m_n$ 的商为 $M_n(k)$ 当且仅当有 $n$ 维绝对单模：正向取自然模，反向其像在扩域后为全矩阵，故原域亦为全矩阵。分裂情形每个 $n$ 都有；非分裂情形，上题 g) 给全部奇数维并排除偶数维，得所求。

---
