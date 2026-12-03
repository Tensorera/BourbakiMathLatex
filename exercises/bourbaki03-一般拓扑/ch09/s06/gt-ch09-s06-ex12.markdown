## 题面

设 X 是可度量化空间，f 是 X 的紧子集的集 $\mathcal{R}(\mathbf{X})$ 到 $\overline{R}$ 中的映射，满足条件 $(\mathrm{CA}_{\mathrm{I}})$（对 X 的两个紧子集）与 $(\mathrm{CA}_{\mathrm{III}})$。对 X 的每个子集 A，用 $f_{*}(\mathrm{A})$ 表示对所有紧子集 K ⊂ A 的数 $f(\mathrm{K})$ 的上确界，用 $f^{*}(\mathrm{A})$ 表示对所有包含 A 的开集 U 的 $f_{*}(\mathrm{U})$ 的下确界。若 $f_{*}(\mathrm{A}) = f_{*}(\mathrm{A})$，则称 A 关于 f 是容许的。

a) 试证：对 X 的每个紧子集 L 与每个 $\varepsilon > 0$，存在开集 $U \supset L$，使对满足 $L \subset K \subset U$ 的 X 的每个紧子集 K，有 $f(K) \leqslant f(L) + \varepsilon$。（用反证法。）由此推出 X 的每个紧子集与每个开子集关于 f 都是容许的。

b) 假设 $f$ 满足下列条件：

(AL) 对 X 的每对紧子集 K, K'，有

$$
f (\mathbf {K} \cup \mathbf {K} ^ {\prime}) + f (\mathbf {K} \cap \mathbf {K} ^ {\prime}) \leqslant f (\mathbf {K}) + f (\mathbf {K} ^ {\prime}).
$$

试证：若 $(\mathbf{K}_i)$ 是具有下列性质的紧集的有限族：

$$
f \left(\bigcup_ {i} \mathrm{K} _ {i}\right) <   + \infty ,
$$

且 $(\mathbf{K}_i')$ 是以同一指标集为指标的另一紧集有限族，使 $\mathbf{K}_i' \subset \mathbf{K}_i$ 且 $f(\mathbf{K}_i') > -\infty$（对每个 $i$），则

$$
f \left(\bigcup_ {i} \mathrm{K} _ {i}\right) - f \left(\bigcup_ {i} \mathrm{K} _ {i} ^ {\prime}\right) \leqslant \sum_ {i} \left(f \left(\mathrm{K} _ {i}\right) - f \left(\mathrm{K} _ {i} ^ {\prime}\right)\right).
$$

设 $(\mathbf{A}_i), (\mathbf{B}_i)$ 是 $\mathbf{X}$ 的子集的两个有限族，具有同一指标集，使 $\mathbf{B}_i \subset \mathbf{A}_i$（对每个 $i$），$f^* \left( \bigcup_i \mathbf{A}_i \right) < +\infty$ 且 $f^*(\mathbf{B}_i) > -\infty$（对每个 $i$）。试证：若 $f$ 满足 (AL)，则

$$
f ^ {*} \left(\bigcup_ {i} \mathrm{A} _ {i}\right) - f ^ {*} \left(\bigcup_ {i} \mathrm{B} _ {i}\right) \leqslant \sum_ {i} \left(f ^ {*} (\mathrm{A} _ {i}) - f ^ {*} (\mathrm{B} _ {i})\right).
$$

[化归到指标集含两个元素的情形。先考虑 $A_{i}$ 与 $B_{i}$ 都是开集的情形，并利用下面的引理：若 $U_{1}, U_{2}$ 是两个开集，K 是包含于 $U_{1} \cup U_{2}$ 中的紧集，则存在紧集 $K_{i} \subset U_{i}$（i = 1, 2），使 $K \subset K_{1} \cup K_{2}$。] c) 假设 f 满足条件 (AL)。试证：对 X 的子集的每个递增序列 $(\mathbf{A}_{n})$（满足 $f^{*}(\mathbf{A}_{n}) > -\infty$），有 $f^{*}\left(\bigcup_{n} \mathbf{A}_{n}\right) = \sup_{n} f^{*}(\mathbf{A}_{n})$[利用 b)]。由此推出：若 f 不取值 $-\infty$（在 $\Re(\mathbf{X})$ 上），则 $f^{*}$ 是 X 上的一个容度。

d) 假设 $f$ 满足条件 (AL)。试证：任意容许集序列 $(\mathbf{A}_n)$（使 $f^*(\mathbf{A}_n) > -\infty$，对每个 $n$）之并是容许的。[利用 b) 与 c)。]

## 解答

---
