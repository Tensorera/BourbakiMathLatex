## 题面

设 X 是拓扑空间。X 的子集所成的集 S 称为饱和的，如果它满足第 2 号的条件 $(\mathbf{F}_{\mathbf{I}}^{\prime})$ 与 $(\mathbf{F}_{\mathbf{II}}^{\prime})$ ，并且 S 中每个集的闭包属于 S。

a) 证明若 X 是正规的且 S 是饱和的并覆盖 X，则集 C(X; R) 在空间 $\tilde{\mathcal{C}}_{\mathfrak{S}}(X; \mathbf{R})$ (第 6 号，定理 2，推论 2)中关于 S-收敛拓扑是稠密的。特别地，C(X; R) 在 $F_{s}(X; \mathbf{R})$ 中稠密。只有当 X 是离散的时，C(X; R) 才在 $F_{s}(X; \mathbf{R})$ 中是闭的。

b) 设 X 是完全正则空间（第 IX 章，§ 1，第 5 号），$\mathfrak{S}_1, \mathfrak{S}_2$ 是 X 的子集所成的两个饱和集，满足 $\mathfrak{S}_1 \subset \mathfrak{S}_2$ 且 $\mathfrak{S}_1 \neq \mathfrak{S}_2$ 。证明 $\mathfrak{S}_1$ -收敛在 $\mathcal{C}(\mathbf{X}; \mathbf{R})$ 上的拓扑严格粗于 $\mathfrak{S}_2$ -收敛的拓扑。

## 解答

**(a)** 给定 \(u\in\widetilde{\mathcal C}_{\mathfrak S}(X;\mathbf R)\) 及其任一基本邻域，该邻域只约束一个 \(A\in\mathfrak S\) 上的误差，因可把有限个约束集合取并。由饱和性 \(\overline A\in\mathfrak S\)，故 \(u|_{\overline A}\) 连续。正规空间的 Tietze 延拓定理给出一个连续实函数 \(v\) 在 \(\overline A\) 上等于 \(u\)，所以 \(v\) 落在该基本邻域。这证明所求稠密性。

逐点情形直接对有限闭集延拓任意规定的值，故任何函数都可逐点逼近。若连续函数族又闭，便等于全部实函数。特别地每点的示性函数皆连续，使每个单点都是开集，因此 \(X\) 离散。离散时反向也成立。

**(b)** 取 \(A\in\mathfrak S_2\setminus\mathfrak S_1\)，考虑在 \(A\) 上与零函数的误差小于 \(1/2\) 的邻域。对任意 \(\mathfrak S_1\)-收敛基本零邻域，设其约束集之并为 \(B\)。由饱和性 \(\overline B\in\mathfrak S_1\)，所以 \(A\not\subset\overline B\)。完全正则性给出连续函数在 \(\overline B\) 上为零而在某个 \(x\in A\setminus\overline B\) 上为 \(1\)。它属于给定的较粗邻域，但不属于前一较细邻域，故严格。

---
