## 题面

**第 4 题**

设 A 为诺特局部环，极大理想为 m。

**a)** 假设 $\mathrm{gr}_{\mathfrak{m}}(\mathrm{A})$ 是分次完全相交环（参见习题 3）。证明 A 的完备化 $\widehat{A}$ 是完全相交的，即是正则局部环对一个由完全相交序列生成的理想的商。

**b)** 设 $x \in \mathfrak{m}$，且 $\xi$ 为 $x$ 在 $\mathfrak{m}^{\nu}/\mathfrak{m}^{\nu+1}$ 中的像，其中 $\nu$ 满足 $x \in \mathfrak{m}^{\nu}$ 且 $x \notin \mathfrak{m}^{\nu+1}$。证明 $e_{\mathfrak{m}}(\mathbf{A}/x\mathbf{A}) = \nu e_{\mathfrak{m}}(\mathbf{A})$ 当且仅当 $\xi$ 不是 $\mathrm{gr}_{\mathfrak{m}}(\mathbf{A})$ 中的零因子，并且在此情形下有 $\mathrm{gr}_{\mathfrak{m}}(\mathbf{A}/x\mathbf{A}) = \mathrm{gr}_{\mathfrak{m}}(\mathbf{A})/\xi\mathrm{gr}_{\mathfrak{m}}(\mathbf{A})$，且 $x$ 不是 A 中的零因子。（令 I 为 $\mathrm{gr}_{\mathfrak{m}}(\mathbf{A})$ 的齐次理想，由 $\eta \in \mathrm{gr}_{\mathfrak{m}}(\mathbf{A})$ 中满足 $\xi\eta = 0$ 的元素构成。考虑 A 的理想 $\mathrm{N}_n = \mathfrak{m}^{\nu+n}:x$，以及从 $\mathrm{I}_n$ 到 $\mathrm{N}_{n+1}/\mathfrak{m}^{n+1}$ 的映射，它将 $\eta \in \mathrm{I}_n$ 送到模 $\mathfrak{m}^{n+1}$ 下的、元素 $y \in A$ 提升 $\eta$ 后的类。我们将证明它是单射，并由此推出不等式

$$
\operatorname{long} _ {\mathbf {A} / \mathfrak {m}} (\mathbf {I} _ {n}) \leqslant \operatorname{long} _ {\mathbf {A} / \mathfrak {m}} (\mathbf {N} _ {n + 1} / \mathfrak {m} ^ {n + 1});\tag{i}
$$

此外，我们将证明等式

$$
(1 - \mathrm{T} ^ {\mathrm{v}}) \mathrm{H} _ {\mathrm{A}} ^ {(1)} = \mathrm{T} ^ {- \mathrm{v}} \mathrm{H} _ {\mathrm{A} / x \mathrm{A}} ^ {(1)} - \sum_ {n \geqslant \mathrm{v}} \operatorname{long} _ {\mathrm{A} / \mathfrak {m}} (\mathrm{N} _ {n} / \mathfrak {m} ^ {n}). \mathrm{T} ^ {n}.\tag{ii}
$$

最后注意到，$\xi$ 是零因子当且仅当 I $\neq$ \{0\}；利用上一习题，由 (i) 推出 $\sum_{n\geqslant 0}\mathrm{long}_{\mathrm{A / m}}(\mathbf{N}_{n + 1} / \mathfrak{m}^{n + 1})$ $\mathbf{T}^n = \frac{\mathbf{S}(\mathbf{T})}{(1 - \mathbf{T})^\nu}$，其中 $\mathbf{S}(1)\neq 0$，并由 (ii) 得到不等式 $e_{\mathfrak{m}}(\mathbf{A} / x\mathbf{A}) > e_{\mathfrak{m}}(\mathbf{A})$。c) 设 $(x_{1},\dots,x_{s})$ 为极大理想 m 中元素组成的序列。假设 $x_{i}\in \mathfrak{m}^{\nu_i}$ 且 $x_{i}\notin \mathfrak{m}^{\nu_i + 1}$，并令 $\xi_{i}$ 为 $x_{i}$ 在 $\mathfrak{m}^{\nu_i} / \mathfrak{m}^{\nu_i + 1}$ 中的类。证明有 $e_{\mathfrak{m}}(\mathbf{A} / x)\geqslant e_{\mathfrak{m}}(\mathbf{A})\nu_{1}\dots \nu_{s}$，且等号成立当且仅当序列 $(\xi_1,\dots,\xi_s)$ 在环 $\mathrm{gr}_{\mathfrak{m}}(\mathbf{A})$ 中是完全相交的。在此情形下，$\mathrm{gr}_{\mathfrak{m}}(\mathbf{A} / x)$ 与 $(\mathrm{gr}_{\mathfrak{m}}(\mathbf{A}))/\xi$ 之间有分次环同构，其中 $\mathbf{x} = \sum_{i}x_{i}\mathbf{A}$，$\xi = \sum_{i}\xi_{i}\mathrm{gr}_{\mathfrak{m}}(\mathbf{A})$。

## 解答

---
