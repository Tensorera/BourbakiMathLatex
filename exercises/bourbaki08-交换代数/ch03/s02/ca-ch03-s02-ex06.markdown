## 题面

**第 6 题** ¶

设 A 为交换环，E 和 F 为两个 A-模，而 (E $_{n}$ )（分别为 (F $_{n}$ )）是 E（分别为 F）上由子 A-模组成的穷竭滤过。在张量积 G = E ⊗A F 上，考虑由 G $_{n}$ = ∑ $_{i+j=n}$ Im(E $_{i}$ ⊗A F $_{j}$ ) 组成的穷竭滤过。

**(a)** 证明复合典范同态

$$
\begin{array}{r l}&(\mathrm{E} _ {i} / \mathrm{E} _ {i + 1}) \otimes_ {\mathrm{A}} (\mathrm{F} _ {j} / \mathrm{F} _ {j + 1}) \rightarrow\\&\qquad (\mathrm{E} _ {i} \otimes_ {\mathrm{A}} \mathrm{F} _ {j}) / (\operatorname{Im} (\mathrm{E} _ {i} \otimes_ {\mathrm{A}} \mathrm{F} _ {j + 1}) + \operatorname{Im} (\mathrm{E} _ {i + 1} \otimes_ {\mathrm{A}} \mathrm{F} _ {j})) \rightarrow \mathrm{G} _ {i + j} / \mathrm{G} _ {i + j + 1}\end{array}
$$

是一个次数为 0 的分次同态（称为典范同态）$\operatorname{gr}(\mathbf{E}) \otimes_{\mathbf{A}} \operatorname{gr}(\mathbf{F}) \to \operatorname{gr}(\mathbf{E} \otimes_{\mathbf{A}} \mathbf{F})$ 的限制，该同态为满射。

**(b)** 证明若 $\operatorname{gr}(\mathbf{E})$ 是平坦 A-模，则当 $\mathrm{E}_m / \mathrm{E}_n$ 时 A-模 $m \leqslant n$ 以及当 $\mathrm{E} / \mathrm{E}_n$ 时 $n \in \mathbf{Z}$ 都是平坦的。

**(c)** 以下假设 $\mathrm{gr}(\mathbf{E})$ 是平坦 A-模，且 $\mathbf{E}$ 是平坦 A-模（若 $(\mathbf{E}_n)$ 是离散滤过，第二个假设由第一个假设推出）。于是 $\mathrm{H}_{ij} = \mathrm{E}_i \otimes_{\mathbf{A}} \mathrm{F}_j$ 被典范地识别为 $\mathbf{G} = \mathbf{E} \otimes_{\mathbf{A}} \mathbf{F}$ 的子模（第一章，第 2 节，第 5 节，命题 4）。证明对于 $\mathbf{R}$ 的任意两个有限子集 $\mathbf{S}$、$\mathbf{Z} \times \mathbf{Z}$，

$$
\left(\sum_ {(i, j) \in \mathbf {R}} \mathrm{H} _ {i j}\right) \cap \left(\sum_ {(h, k) \in \mathbf {S}} \mathrm{H} _ {h k}\right) = \mathrm{H} _ {\sup (i, h), \sup (j, k)}\tag{*}
$$

其中第二个和式中的 $(i,j,h,k)$ 遍历 $R \times S$。（若 R 和 S 各自只含一个元素，使用第一章，第 2 节，第 6 节，命题 7。若 p 是 R 或 S 的元素中出现的指标 i 和 h 的最大值，q 是其中出现的指标 j 和 k 的最小值，考察 (*) 两边在典范同态

$$
\mathbf {E} \otimes_ {\mathbf {A}} \mathbf {F} _ {q} \rightarrow (\mathrm{E} / \mathrm{E} _ {p}) \otimes_ {\mathbf {A}} \mathbf {F} _ {q}
$$

下的像，并对 $\operatorname{Card}(\mathbf{R}) + \operatorname{Card}(\mathbf{S})$ 作归纳。）

**(d)** 由 (c) 推出 (a) 中定义的典范同态于是为双射。

## 解答

**(a)** 由张量积的右正合性，第一箭头把源识别为所写的商。第二箭头良定义，因为 $E_i\otimes F_{j+1}$ 和 $E_{i+1}\otimes F_j$ 都映入 $G_{i+j+1}$。把各二元指标的映射相加即得次数零的分次同态；$G_n$ 按定义为 $i+j=n$ 的像之和，所以满射。

**(b)** 每个 $E_i/E_{i+1}$ 是平坦的直因子。沿有限滤过作平坦模的扩张，得 $E_m/E_n$ 平坦；再利用滤过穷竭性，$E/E_n$ 为 $m\le n$ 的这些模的过滤直极限，故平坦。

**(c)** 题面右端应带对 $R\times S$ 的求和号。由 (b) 与 $E$ 平坦，$E_i$ 平坦，且对任意模与 $E_i\hookrightarrow E$ 张量仍单射，故确有 $H_{ij}=E_i\otimes F_j$ 的子模识别。用有限集合总基数归纳；某个集合空时显然。设 $p$ 是所有第一坐标的最大值，$q$ 是所有第二坐标的最小值，在 $E\otimes F_q$ 中取投影到 $(E/E_p)\otimes F_q$，其核为 $H_{p,q}$。在商中，$i=p$ 的项消失；诱导滤过的各分次项仍平坦，且 $E/E_p$ 平坦。故归纳可在商中应用。将所得的两两最大指标项提升，任意交中元素模 $H_{p,q}$ 已属于题定的和。

写 $U_R=\sum_R H_{ij}$，$j_R=\min_{(i,j)\in R}j$。投影到 $(E/E_p)\otimes F_q$ 时，$U_R$ 包含在 $E\otimes F_{j_R}$ 内，后者的核为 $H_{p,j_R}$，因为 $(E/E_p)\otimes F_{j_R}\hookrightarrow(E/E_p)\otimes F_q$ 单射。反过来 $H_{p,j_R}\subset U_R$，由实现 $j_R$ 的那一项可见。故 $U_R\cap H_{p,q}=H_{p,j_R}$，对 $S$ 同理。二者的交为 $H_{p,\max(j_R,j_S)}$，它已包含于对应两个实现最小值的指标的两两最大项。这个核分析完成归纳，另一包含显然。

**(d)** 固定次数 $n$。若有限和 $\sum_{i+j=n}x_{ij}$（$x_{ij}\in H_{ij}$）落在 $G_{n+1}$，则每个 $x_{ij}$ 属于 $H_{ij}$ 与其余这些项及有限个次数 $n+1$ 项之和的交。由 (c)，各两两最大指标至少有一坐标严格大于 $i$ 或 $j$，故这些交包含于 $H_{i+1,j}+H_{i,j+1}$。于是每个 $x_{ij}$ 在 (a) 的源中的对应分量都为零，由 (a) 的第一商识别即知典范映射单射。

---
