## 题面

**第 24 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

所考察的所有 g-模（习题14和15中的模除外）均假定为有限维的。

令 $A$ 为幺元结合代数，$M$ 为其有限余维双边理想的集合。

**a)** 令 $\mathrm{U}^*$ 为 U 的向量空间对偶。若 $\theta \in \mathrm{U}^*$，证明下列性质等价：

**(i)** 存在 $\mathfrak{m} \in \mathrm{M}$，使得 $\theta(\mathfrak{m}) = 0$；

**(ii)** 存在两个有限族 $(\theta_{i}^{\prime})$ 和 $(\theta_{i}^{\prime\prime})$，它们由 $U^{*}$ 中的元素组成，使得

$$
\theta (x y) = \sum_ {i} \theta_ {i} ^ {\prime} (x) \theta_ {i} ^ {\prime \prime} (y) \quad \text { for   all } x, y \in \mathrm{U}.
$$

具有这些性质的元素 $\theta$ 构成 $\mathrm{U}'$ 的子空间，它与《代数》第III章§11习题27中记为 $\mathrm{U}^*$$\mathrm{B}'$ 的空间重合。$\mathrm{U}'$ 上存在唯一的余代数结构，其余积 $c: \mathrm{U}' \to \mathrm{U}' \otimes \mathrm{U}'$ 由下式给出

$$
c (\theta) = \sum_ {i} \theta_ {i} ^ {\prime} \otimes \theta_ {i} ^ {\prime \prime},
$$

其中 $\theta_i', \theta_i'' \in \mathrm{U}'$ 满足 $\theta(xy) = \sum_{i} \theta_i'(x) \theta_i''(y)$ 对所有 $x, y \in \mathrm{U}$ 成立，参见~(ii)。

余代数 $\mathrm{U}'$ 是由子空间 $(\mathrm{U} / \mathfrak{m})^*$（$\mathfrak{m} \in \mathrm{M}$）构成的递增滤过的并；这些子空间都是有限维的。$\mathrm{U}'$ 的对偶可以与代数 $\hat{\mathrm{U}} = \varprojlim \mathrm{U} / \mathfrak{m}$ 相识别；若给 $\hat{\mathrm{U}}$ 赋予 $\mathrm{U} / \mathfrak{m}, \mathfrak{m} \in \mathrm{M}$ 上的离散拓扑的射影极限拓扑，则 $\hat{\mathrm{U}}$ 上的连续线性形式正是 $\mathrm{U}'$ 中的元素。

**b)** 令 E 为有限维左 U-模。其湮没子 $m_{E}$ 属于 M；复合 $\hat{U} \to U/m_{E} \to \text{End}(E)$ 赋予 E 一个左 $\hat{U}$-模结构。若 F 为有限维左 U-模，则线性映射 $f : E \to F$ 是 U-同态，当且仅当它是 $\hat{U}$-同态。若 $a \in E, b \in E^{*}$，线性形式 $\theta_{a,b} : x \mapsto \langle xa, b \rangle$ 属于 $U'$，且

$$
\langle x, \theta_ {a, b} \rangle = \langle x a, b \rangle \quad \text { for   all } x \in \hat {\mathrm{U}}.
$$

当 E 变化时，$\theta_{a,b}$（其中 $a,b$ 变化）生成 $k$-向量空间 U'。

**c)** 令 $X_{U}$ 为有限维左 U-模的同构类集合。对所有 $E \in X_{U}$，令 $u_{E}$ 为 E 的 k-线性自同态；假设

$$
f \circ u _ {\mathrm{E}} = u _ {\mathrm{F}} \circ f \quad \text { for   all   E, F } \in X_{U} \text { and } f \in \operatorname{Hom} _ {\mathrm{U}} (\mathrm{E,F}).
$$

证明存在唯一的元素 $x \in \hat{U}$，使得 $x_{E} = u_{E}$ 对所有 $E \in X_{U}$ 成立。（化归到 U 为有限维的情形。）

## 解答

---
