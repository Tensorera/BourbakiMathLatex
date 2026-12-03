## 题面

**第 26 题**

在习题 1 至 27 中，p 表示一个固定的素数。若 A 是一个环，则维特向量环 W(A) 指的是依附于素数 p 的那个维特向量环。

设 M 是分母为 $p$ 的幂的正有理数的集合，赋以由加法给出的幺半群结构。设 $k$ 是特征为 $p$ 的完满域。我们给 $W(k)$ 及其分式域 K 赋以由 $W(k)$ 的赋值给出的拓扑。设 $n$ 是正整数。设 C 是积幺半群 $M^n$ 在 K 上的代数。对 $1 \leqslant i \leqslant n$，我们以 $T_i$ 表示 M 中第 $i$ 个分量为 1 而其余分量皆为 0 的元素在 C 中的像，且对 $\alpha \in M^n$，我们以 $T^\alpha$ 表示 $\alpha$ 的像。对 $\alpha \in M^n$，我们令

$$
\mathrm{den} (\alpha) = \sup _ {1 \leqslant i \leqslant n} \left(p ^ {- \inf (0, w _ {p} (\alpha_ {i}))}\right)
$$

其中 $w_p$ 表示 $p$ 进赋值（在 $\mathbf{Q}$ 上）。我们以 A 表示环 $k[\mathrm{T}_1, \ldots, \mathrm{T}_n]$，以 B 表示环 $\mathrm{W}(k)[\mathrm{T}_1, \ldots, \mathrm{T}_n]$，以 $\overline{\mathrm{B}}$ 表示 $\mathbf{M}^n$ 在 $\mathrm{W}(k)$ 上的幺半群代数，以 $\overline{\mathrm{A}}$ 表示 $\mathbf{M}^n$ 在 $k$ 上的幺半群代数。我们把 A 看作 $\overline{\mathrm{A}}$ 的子环，B 看作 $\overline{\mathrm{B}}$ 的子环，$\overline{\mathrm{B}}$ 看作 C 的子环。

设 E 是 C 中形如 $\sum_{\alpha \in \mathbf{M}^n} \text{den}(\alpha) a_\alpha T^\alpha$ 的元素的集合，其中有限支撑族 $(a_\alpha)$ 由 $\mathbf{W}(k)$ 的元素组成。

设 F 是 C 的自同构，它在 W(k) 上与弗罗贝尼乌斯自同构相重合，且满足 $\mathrm{F}(\mathrm{T}_{i}^{\alpha}) = \mathrm{T}_{i}^{p\alpha}$（对每个 $i$，$1 \leqslant i \leqslant n$，以及每个 $\alpha \in M$）；并设 V 是由 $V = pF^{-1}$ 定义的 C 的加法群的自同构。

**a)** E 是 C 的子环，包含 B 且在 F 与 V 下稳定。

**b)** E 是一个 W(k) -模，且是它的诸子模 $V^iB$（$i \in \mathbf{N}$）之和。

**c)** 我们有 $\bigcap_{i\in\mathbb{N}}\mathbf{V}^{i}\mathbf{E} = 0$。

d) 对所有 $i\in \mathbf{N}$，有 $\mathbf{B}\cap \mathbf{V}^i\mathbf{E} = p^i\mathbf{B}$

**e)** 以 $\rho: \overline{\mathbf{B}} \to \overline{\mathbf{A}}$ 表示把 $\mathbf{M}^n$ 的元素的系数模 $p\mathbf{W}(k)$ 约化而得到的映射。则有 $\rho(\mathbf{E}) = \mathbf{A}$，且 $\rho$ 诱导出 E/VE 到 A 上的一个同构 $\rho'$。

**f)** 对每个整数 $r \geqslant 0$，$V^r E / V^{r+1}E$ 是 $\mathbf{E} / VE$ 上的模。借助于 $\rho^{-1}$，可以把它看作 A -模。从 A 到 $V^r E / V^{r+1}E$ 的、把 $a \in A$ 映为 $V^r e$（其中 $e \in E$ 取遍满足 $\rho(e) = a$ 的元素）的类的映射，是 A -模 $\varphi_*^r A$（第 44 页，习题 13）到 A -模 $V^r E / V^{r+1}E$ 上的同构。

**g)** 存在唯一的 $\mathbf{W}(k)$ -代数同态 $\sigma: \overline{\mathbf{B}} \to \mathbf{W}(\overline{\mathbf{A}})$，使得对 $1 \leqslant i \leqslant n$ 与 $r \in \mathbf{M}$，有 $\sigma(\mathrm{T}_i^r) = \tau_{\overline{\mathbf{A}}}(\mathrm{T}_i^r)$。我们有 $\sigma \circ \mathbf{F} = \mathbf{F}_{\overline{\mathbf{A}}} \circ \sigma$ 与 $\sigma \circ \mathbf{V} = \mathbf{V}_{\overline{\mathbf{A}}} \circ \sigma$（受第 44 页习题 14 的启发）。

$h)$ 同态 $\sigma$ 诱导出 W(k) -代数的同态 $\tilde{\sigma}: E \to W(A)$，它是从 E 到 W(A) 的、满足 $\tilde{\sigma}(T_i) = \tau_A(T_i)$（对 $1 \leqslant i \leqslant n$）且 $\tilde{\sigma} \circ V = V_A \circ \tilde{\sigma}$ 的唯一的 W(k) -同态。

**i)** 对每个整数 $r \geqslant 1$，$\tilde{\sigma}$ 诱导出从 E/VE 到 W $_{r}$ (A) 上的同构（利用第 44 页习题 13）；$\tilde{\sigma}$ 是单射。

**j)** 设 $\hat{C}$ 是 C 对 $p$ 进拓扑的完备化。对每个 $x \in \hat{C}$，存在唯一的由 K 的元素组成的族 $(a_{\alpha})_{\alpha \in M^{n}}$，使得 $a_{\alpha}$ 当 $\alpha$ 沿 $M^{n}$ 的有限子集的余集组成的滤子趋于无穷时趋于 0，且 $x$ 是族 $a_{\alpha}T^{\alpha}$ 的和。

$k)$ 设 $\hat{\mathbf{E}}$ 是由形如 $x = \sum_{\alpha \in \mathbf{M}^n}\mathrm{den}(\alpha)a_\alpha \mathrm{T}^\alpha$ 的元素（$\hat{\mathrm{C}}$ 中的元素）所成的集合，这些元素满足 $a_{\alpha}\in \mathbf{W}(k)$（对所有 $\alpha\in\mathbf{M}^{n}$）。证明 $\tilde{\sigma}:E\to\mathbf{W}(\mathbf{A})$ 可延拓为从 $\hat{\mathbf{E}}$ 到 $\mathbf{W}(\mathbf{A})$ 上的同构。

## 解答

---
