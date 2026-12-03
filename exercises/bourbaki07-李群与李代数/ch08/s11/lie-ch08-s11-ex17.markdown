## 题面

**第 17 题** ¶

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

令 $(x, h, y)$ 为一个主 $\mathfrak{sl}_2$ 三元组，位于半单代数 $\mathfrak{g}$ 中。对所有 $i \in \mathbf{Z}$，以 $\mathfrak{g}_i$ 表示 ad $h$ 相应于特征值 $i$ 的特征子空间；我们有 $\mathfrak{g} = \bigoplus_{i \in \mathbf{Z}} \mathfrak{g}_i$，且 $\mathfrak{g}_i = 0$（当 $i$ 为奇数）。直和 $\mathfrak{b}$——诸 $\mathfrak{g}_i$（$i \geq 0$）之和——是 $\mathfrak{g}$ 的 Borel 子代数，而 $\mathfrak{g}_0$ 是嘉当子代数。

**a)** 证明对所有 $z \in \mathfrak{b}$，$y + z$ 在 $\mathfrak{g}$ 中的交换子的维数为 $l = \operatorname{rk}(\mathfrak{g})$。

**b)** 令 I 为 $\mathfrak{g}$ 上的不变多项式函数代数，$\mathrm{P}_1, \ldots, \mathrm{P}_l$ 为生成 I 的 I 中齐次元素；置 $\deg(\mathrm{P}_i) = k_i = m_i + 1$。证明 $\mathfrak{c}$（$x$ 在 $\mathfrak{g}$ 中的交换子）具有基 $x_1, \ldots, x_l$，其中 $x_i \in \mathfrak{g}_{2m_i}$（参见习题11）。

**c)** 令 $i \in \{1, l\}$，并令 $J_i$（分别地 $K_i$）为由 $j \in (1, l)$（满足 $m_j = m_i$（分别地 $m_j < m_i$））组成的集合。令 $f_i \in k[X_1, \ldots, X_l]$ 为使得

$$
f _ {i} \left(a _ {1}, \dots , a _ {l}\right) = \mathrm{P} _ {i} \left(y + \sum_ {j = 1} ^ {j = l} a _ {j} x _ {j}\right) \quad \text { for } \left(a _ {j}\right) \in k ^ {l}.
$$

证明 $f_{i}$ 是线性型 $\mathrm{L}_i$（关于诸 $\mathrm{X}_j$，$j \in \mathrm{J}_i$）与一个多项式（关于诸 $\mathrm{X}_j$，$j \in \mathrm{K}_i$）之和。（若 $t \in k^*$，则 $\mathfrak{g}$ 上等于 $t^i$（在 $\mathfrak{g}_i$ 上）的自同构属于 $\operatorname{Aut}_0(\mathfrak{g})$，它把 $y$ 变为 $t^{-2}y$，把 $x_j$ 变为 $t^{2m_j}x_j$。利用 $\mathrm{P}_i$ 在该自同构下的不变性。）

$d)$ 令 $\mathrm{P}$ 为从 $\mathfrak{g}$ 到 $k^l$ 的、由诸 $\mathrm{P}_i$ 定义的映射。若 $z \in \mathfrak{g}$，以 $\mathrm{D}_z\mathrm{P} : \mathfrak{g} \to k^l$ 表示 $\mathrm{P}$ 在 $z$ 处的切线性映射（第VII章附录I第2节）。

证明 $\mathfrak{c}\cap\operatorname{Im}\operatorname{ad}(y-x)=0$（相对于由所给 $sl_{2}$ 三元组生成的子代数，把 g 分解为单子模的直和）。由此推出 $D_{y-x}P$ 在 c 上的限制是从 c 到 $k^{l}$ 的同构（利用前一习题及§8的习题18 a)）。利用这一结果证明，c) 中定义的线性型 $L_{i}$ 的行列式 $\neq0$，并由此推出下列结果：

$d_{1})$ 多项式 $f_{1},\ldots ,f_{l}$ 代数无关，且生成 $k[\mathrm{X}_1,\dots ,\mathrm{X}_l]$；

$d_{2})$ 映射 $z \mapsto \mathrm{P}(y + z)$（从 $\mathfrak{c}$ 到 $k^{l}$）是双射多项式映射，且其逆映射也是多项式映射；

$d_{3})$ 对所有 $z\in y + \mathfrak{c}$，线性映射 $\mathrm{D}_z\mathrm{P}|\mathfrak{c}$ 的秩为 $l$。

特别地，映射 $\mathrm{P}:\mathfrak{g}\to k^l$ 是满射。

**e)** 若 $k$ 代数闭，则 $\mathfrak{g}$ 中每个交换子维数为 $l$ 的元素都经 $\mathrm{Aut}_0(\mathfrak{g})$ 共轭于 $y + \mathfrak{c}$ 的唯一元素。

$f$ ) 给出一个没有主 $\mathfrak{sl}_2$ 三元组且映射 $\mathrm{P}$ 非满射的单李代数的例子（取 $k = \mathbf{R}$ 及 $l = 1$）。

## 解答

---
