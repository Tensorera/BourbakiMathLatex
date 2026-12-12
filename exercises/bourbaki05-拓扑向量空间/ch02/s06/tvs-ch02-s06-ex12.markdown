## 题面

**a)** 设 E 是一个向量空间，$(\mathrm{E}_{\alpha})_{\alpha\in\mathrm{A}}$ 是 E 的子空间的一个递增定向族，其并为 E；设每个 $E_{\alpha}$ 上带有一个局部凸拓扑 $T_{\alpha}$ ，使得对 $\alpha\leqslant\beta$ ，典范单射 $E_{\alpha}\to E_{\beta}$ 连续。设 T 是 E 上的拓扑，它是诸 $T_{\alpha}$ 的归纳极限（II, 第 29 页, 例 II）；证明：E 的对偶 $E'$ （对 T 而言）带拓扑 $\sigma(\mathrm{E}',\mathrm{E})$ 可以典范地等同于诸对偶 $E'_{\alpha}$ 带拓扑 $\sigma(\mathrm{E}'_{\alpha},\mathrm{E}_{\alpha})$ 的投影极限。

**b)** 设 $(\mathbf{X}_{\alpha},\phi_{\alpha \beta})$ 是与指标的一个定向集 A 相对应的非空集合的投影体系，使得诸 $\phi_{\alpha \beta}$ 都是满射且 $\varprojlim \mathbf{X}_{\alpha} = \emptyset$ $(\mathbf{S},\mathbf{III},\S 7,\text{exerc. }4)$ 。令 $\mathbf{F}_{\alpha} = \mathbf{R}^{(\mathbf{X}_{\alpha})}$ ，并用 $f_{\alpha \beta}:\mathrm{F}_{\beta}\to \mathrm{F}_{\alpha}$ （对 $\alpha \leqslant \beta$ ）表示从 $\phi_{\alpha \beta}$ 典范地导出的线性映射（A, II, § 1.11, cor. 1）。如果我们给每个 $\mathbf{F}_{\alpha}$ 装备其因子的直和拓扑，那么对偶 $\mathrm{E}_{\alpha} = \mathrm{F}_{\alpha}'$ （$\mathrm{F}_{\alpha}$ 的对偶）带弱拓扑 $\sigma(\mathrm{E}_{\alpha}, \mathrm{F}_{\alpha})$ 可以等同于乘积空间 $\mathbf{R}^{\mathbf{X}_{\alpha}}$ ，且 ${}^{t}f_{\alpha\beta}$ 是 $\mathrm{E}_{\alpha}$ 到 $\mathrm{E}_{\beta}$ 的一个闭子空间上的同构，该子空间在 $\mathrm{E}_{\beta}$ 中有拓扑补。证明：在 $\mathrm{E} = \varinjlim \mathrm{E}_{\alpha}$ 上（对诸 ${}^{t}f_{\alpha\beta}$ 而言），诸 $\mathrm{E}_{\alpha}$ 的拓扑的归纳极限是最粗的拓扑（从而非 Hausdorff）（利用 $a$ 并注意到 $\varprojlim \mathrm{F}_{\alpha} = \{0\}$ ）。

## 解答

**a)** 连续线性型在各 $E_\alpha$ 上的限制相容。反过来，一族相容的连续线性型在 $\bigcup E_\alpha$ 上定义唯一线性型，由局部凸终拓扑的定义连续。因此得到线性双射。左侧弱拓扑由在每个 $x\in E$ 的取值给出，而 $x$ 属于某个 $E_\alpha$，其取值就是相应坐标上的取值；右侧的投影极限拓扑由这些相同的取值给出。于是也是拓扑同构。

**b)** $F_\alpha=\mathbf R^{(X_\alpha)}$ 带最细局部凸拓扑，所有代数线性型连续，所以 $E_\alpha$ 确为 $\mathbf R^{X_\alpha}$，其弱拓扑就是逐坐标拓扑。对偶映射是 $g\mapsto g\circ\phi_{\alpha\beta}$，其像由“在同一纤维上值相等”的闭关系给出。选取 $\phi_{\alpha\beta}$ 的集合论截面 $s$，$h\mapsto h\circ s$ 是连续左逆，故此嵌入严格且其像有拓扑补。由 a)，归纳极限的连续对偶为 $\varprojlim F_\alpha$，因此归纳极限拓扑平凡当且仅当后者为零：非平凡的局部凸拓扑总有非零连续半范数，再用 Hahn–Banach 得非零连续线性型。

原题的假设一般不足以保证这个线性投影极限为零。取不可数集 $S$，指标为其有限子集 $J$（按包含定向），令 $X_J$ 为从 $J$ 到 $\mathbf N$ 的单射集，过渡映射为限制，显然满射。一个相容点族会给出从 $S$ 到 $\mathbf N$ 的单射，故集合投影极限为空。现在构造相容有限支撑实系数族 $(a_J)$。在空指标处取 $a_\varnothing=1$。对 $|J|$ 归纳，假定各真子集处的向量已相容地选好。对这个 $J$，从 $a=0$ 出发，逐一修正到各余一面 $J\setminus\{i\}$ 的推前。设当前在该面上的差为 $\delta=a_{J\setminus\{i\}}-a|_{J\setminus\{i\}}$（竖线表示线性推前）。因支撑有限，可选未出现在 $\delta$ 支撑任何单射值域内的整数 $k$，将其每个单射延到 $J$ 并令新坐标 $i$ 取共同值 $k$，得到提升 $\widetilde\delta$。在当前面上它的推前是 $\delta$。对任一已处理的面 $J\setminus\{j\}$，$\delta$ 在 $J\setminus\{i,j\}$ 上的推前为零（既有边缘值已修正且目标相容）。由于添加坐标 $i$ 时取同一个 $k$，$\widetilde\delta$ 在这个已处理面上的推前也为零。故 $a+\widetilde\delta$ 修复本面而不改变前面的结果。逐面修正结束得到 $a_J$。所有推前相容且空指标分量为 $1$，所以线性投影极限非零。

若另外要求任一可数指标集有上界，则题目意图中的结论成立。对任一相容向量族，支撑大小随指标不减，因为旧支撑里的每点至少有一个新支撑点投到它。若大小无界，取一列大小趋于无穷的指标并取共同上界，会迫使一个支撑无穷，矛盾。因此大小取得最大值。在达到该最大值的指标之上的共尾子系中，各支撑间的映射必为双射，因为后者必须覆盖大小相同的前者。若最大值大于零，选任一支撑点即可沿这些双射产生整个共尾系统的相容点族，继而得到 $\varprojlim X_\alpha$ 中一点，矛盾。故向量族为零。该修正版适用于以可数序数为指标的经典例子。 [Bergman, Some Empty Inverse Limits, §4](https://math.berkeley.edu/~gbergman/papers/unpub/emptylim.pdf#page=6)

---
