## 题面

**第 20 题**

设 A 为诺特环，M 为有限生成的 A-模，$q_{1}, \ldots, q_{k}$ 为 A 的理想，且对于每个 i，$M/q_{i}M$ 具有有限长度。假设 $M \neq 0$，并置 $d = \dim_{\mathbf{A}}(\mathbf{M})$。a) 证明 $M/q_{1}^{n_{1}} \ldots q_{k}^{n_{k}}M$ 对每个由正整数组成的 k-元组 $(n_{1}, \ldots, n_{k})$ 都具有有限长度。

**b)** 考虑类型为 $\mathbf{N}^k$ 的分次环 H，使得

$$
\mathrm{H} _ {n _ {1}, \dots , n _ {k}} = \mathfrak {q} _ {1} ^ {n _ {1}} \mathfrak {q} _ {2} ^ {n _ {2}} \dots \mathfrak {q} _ {k} ^ {n _ {k}} / \mathfrak {q} _ {1} ^ {n _ {1} + 1} \mathfrak {q} _ {2} ^ {n _ {2}} \dots \mathfrak {q} _ {k} ^ {n _ {k}},
$$

以及分次 H-模 N，使得

$$
\mathrm{N} _ {n _ {1}, \dots , n _ {k}} = \mathrm{q} _ {1} ^ {n _ {1}} \mathrm{q} _ {2} ^ {n _ {2}} \dots \mathrm{q} _ {k} ^ {n _ {k}} \mathrm{M} / \mathrm{q} _ {1} ^ {n _ {1} + 1} \mathrm{q} _ {2} ^ {n _ {2}} \dots \mathrm{q} _ {k} ^ {n _ {k}} \mathrm{M};
$$

证明 N 是有限生成的分次 H-模，由 $N_{0,\ldots,0}$ 及有限个次数为 $\mathbf{Z}^{k}$ 的标准基向量的元素生成。

由此推出，存在多项式 $\mathbf{Q}(\mathrm{T}) \in \mathbf{Z}[\mathrm{T}_1,..,\mathrm{T}_k]$ 及整数 $s_1 \geqslant 1, ..., s_k \geqslant 1$，使得有

$$
\sum_ {n \in \mathbb {N} ^ {k}} \operatorname{long} _ {\mathrm{A}} (\mathrm{H} _ {n}). \mathrm{T} ^ {n} = \frac {\mathrm{Q} (\mathrm{T})}{(1 - \mathrm{T} _ {1}) ^ {s _ {1}} \dots (1 - \mathrm{T} _ {k}) ^ {s _ {k}}}.
$$

（我们对 d 使用归纳法。）

**c)** 由此，通过将 § 6, no. 1 的结果延拓到 $\mathbf{Z}((\mathrm{T}_{1},\ldots,\mathrm{T}_{k}))$，推出存在整数 $c(\alpha_{1},\ldots,\alpha_{k})$，对应于序列 $(\alpha_{1},\ldots,\alpha_{k})$，其中 $|\alpha| = \sum_{i=1}^{k}\alpha_{i} = d$，使得有

$$
e _ {\mathfrak {q} _ {1} ^ {\nu_ {1}} \dots \mathfrak {q} _ {k} ^ {\nu_ {k}}} (\mathbf {M}) = \sum_ {| \alpha | = d} \frac {d !}{\alpha_ {1} ! \dots \alpha_ {k} !} c (\alpha_ {1},..., \alpha_ {k}) v _ {1} ^ {\alpha_ {1}}... v _ {k} ^ {\alpha_ {k}}
$$

其中 $(\mathbf{v}_1,\dots,\mathbf{v}_k)$ 属于 $\mathbf{N}^k$

**d)** 现在假设 A 是剩余域为无限域 κ 的局部环。利用分次 H-模 N 的表面元素的存在性，证明有

$$
c (\alpha_ {1}, \dots , \alpha_ {k}) = \inf _ {\mathbf {q} _ {\alpha}} (e _ {\mathbf {q} _ {\alpha}} (\mathbf {M}))
$$

其中 $q_{\alpha}$ 遍历 A 的理想集，这些理想分别由 $\alpha_{1}$ 个 $q_{1}$ 中的元素、$\alpha_{2}$ 个 $q_{2}$ 中的元素、…、$\alpha_{k}$ 个 $q_{k}$ 中的元素生成。有时我们将 $e(\mathbf{q}_{1}^{[\alpha_{1}]} + \cdots + \mathbf{q}_{k}^{[\alpha_{k}]}; \mathbf{M})$ 记为整数 $c(\alpha_{1}, \ldots, \alpha_{k})$；当 M = A 时，简写为 $e(\mathbf{q}_{1}^{[\alpha_{1}]} + \cdots + \mathbf{q}_{k}^{[\alpha_{k}]})$。e) 证明等式

$$
e _ {\mathfrak {q} _ {1}, \mathfrak {q} _ {2}} (\mathbf {M}) = \sum_ {i = 1} ^ {d} \binom {d} {i} e (\mathfrak {q} _ {1} ^ {[ i ]} + \mathfrak {q} _ {2} ^ {[ d - i ]}; \mathbf {M}).
$$

**f)** 证明有：

$$
e \left(\overline {{{\mathfrak {q}}}} _ {1} ^ {[ \alpha_ {1} ]} + \dots + \overline {{{\mathfrak {q}}}} _ {k} ^ {[ \alpha_ {k} ]}; \mathrm{M}\right) = e \left(\mathfrak {q} _ {1} ^ {[ \alpha_ {1} ]} + \dots + \mathfrak {q} _ {k} ^ {[ \alpha_ {k} ]}; \mathrm{M}\right)
$$

其中 $\overline{\mathfrak{q}}_{i}$ 表示理想 $\mathfrak{q}_{i}$ 在 A 中的整闭包（参见习题 19）。

## 解答

---
