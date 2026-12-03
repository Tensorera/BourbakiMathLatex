## 题面

设 T 为局部紧空间，U 为 T 上的一致结构，且存在一个围道 $V_{0}$，使得 $V_{0}(t)$ 对所有 $t \in T$ 都是紧的（GT, II, §4, Exer. 9）。另一方面，令 $\Gamma$ 为 T 的同胚群，它关于一致结构 U 一致等度连续，并且存在 $a \in T$，其在 $\Gamma$ 下的轨道稠密。证明 T 上存在一个正测度 $\neq 0$，它在 $\Gamma$ 下不变，并且除一个常数因子外唯一。可按如下方式进行：

$1^{\circ}$ 关于不变测度的存在性，采用第 2 号定理 1 的方法；先证明：若 K 是 T 的一个紧子集，U 是 $a$ 的一个开邻域，则存在有限个元素 $\sigma_{i} \in \Gamma$，使得 $\mathrm{K} \subset \bigcup \sigma_{i}(\mathrm{U})$。

$2^{\circ}$ 关于唯一性，首先注意，$\mathcal{U}$ 的围道中在每个 $\sigma \times \sigma$（$\sigma \in \Gamma$）这个 T × T 的同胚下不变者，构成围道的一个基本系 $\mathfrak{S}$。对于 T 的每个相对紧集 A ⊂ T，以及每个具有非空内点的相对紧集 B ⊂ T，令 (A : B) 为用形如 $\sigma$ B（$\sigma \in \Gamma$）的集合覆盖 A 所需的最少集合数；若 C ⊂ T 是第三个具有非空内点的相对紧集，则 (A : C) ≤ (A : B)(B : C)。令 K 为 T 的一个紧子集，令 L ⊃ K 为相对紧开集，令 V ∈ $\mathfrak{S}$ 为包含于 V0 中的对称开围道，使得 V(K) ⊂ L，并令 W ∈ $\mathfrak{S}$ 为包含于 V 中的对称闭围道。对每个满足 UW ⊂ V 且 WU ⊂ V 的对称围道 U ∈ $\mathfrak{S}$，以及每个 T 上的正测度 $\nu$，它在 $\Gamma$ 下不变，有

**(1)**

$$
\big (\mathrm{W} (a): \mathrm{U} (a) \big) \nu (\mathrm{K}) \leqslant \big (\mathrm{L}: \mathrm{U} (a) \big) \nu \big (\mathrm{V} (a) \big)\tag{2}
$$

$$
\bigl (\mathrm{K}: \mathrm{U} (a) \bigr) \nu \bigl (\mathrm{W} (a) \bigr) \leqslant \bigl (\mathrm{V} (a): \mathrm{U} (a) \bigr) \nu (\mathrm{L}).
$$

为此，证明：若 $(\sigma_i(\mathrm{U}(a)))$ 是由 $(\mathrm{L}:\mathrm{U}(a))$ 个集合构成的 L 的一个覆盖，则每个 $x\in \mathbf{K}$ 至少属于 $(\mathrm{W}(a):\mathrm{U}(a))$ 个形如 $\sigma_{i}(\mathrm{V}(a))$ 的集合，并且每个 $y\in \mathrm{L}$ 至多属于 $(\mathrm{V}(a):\mathrm{U}(a))$ 个形如 $\sigma_{i}(\mathrm{W}(a))$ 的集合（注意，若 $y\in \sigma_i(\mathrm{W}(a))$，则 $\sigma_{i}(\mathrm{U}(a))$ 包含于 $\mathrm{V}(x)$ 中）。

令 $\mathfrak{F}$ 为一个比 $\mathfrak{S}$ 的截面滤子更细的超滤；令 $A_0$ 为 T 中一个非空的相对紧开集，并置 $\lambda_U(A) = (A: U(a)) / (A_0: U(a))$，其中 $U \in \mathfrak{S}$ 为对称围道，A 为 T 的相对紧子集。令 $\lambda(A) = \lim_{\mathfrak{F}} \lambda_U(A)$；对 T 的每个紧子集 K，置 $\lambda'(K) = \inf \lambda(B)$，其中 B 遍历 K 的相对紧开邻域的集合。由 (1) 和 (2) 推出

$$
\begin{array}{r} \lambda^ {\prime} \big (\mathrm{W} (a) \big) \nu (\mathrm{K}) \leqslant \lambda (\mathrm{L}) \nu \big (\mathrm{W} (a) \big) \\ \lambda^ {\prime} (\mathrm{K}) \nu \big (\mathrm{W} (a) \big) \leqslant \lambda^ {\prime} \big (\mathrm{W} (a) \big) \nu (\mathrm{L}). \end{array}
$$

由此可知，若 $K_{1}, K_{2}$ 是 T 的两个紧子集，且 $L_{1} \supset K_{1}$、$L_{2} \supset K_{2}$ 是两个相对紧开集，则

$$
\lambda^ {\prime} (\mathrm{K} _ {1}) \nu (\mathrm{K} _ {2}) \leqslant \lambda (\mathrm{L} _ {2}) \nu (\mathrm{L} _ {1}),
$$

最后得到 $\lambda^{\prime}(\mathrm{K}_{1})\nu (\mathrm{K}_{2}) = \lambda^{\prime}(\mathrm{K}_{2})\nu (\mathrm{K}_{1})$

## 解答

---
