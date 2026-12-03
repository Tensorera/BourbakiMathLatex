## 题面

**第 36 题**

设 A 是一个环。设 $n, m$ 属于 $\mathbf{J}$，并令 $d = \operatorname{pgcd}(n, m)$。

**a)** 映射 $\boldsymbol{a} \mapsto \mathbf{F}_{n}(\boldsymbol{a}) = (\mathbf{F}_{n,r}(\boldsymbol{a}))_{r \in \mathbf{J}}$ 是环 U(A) 的自同态，且有 $F_{n} \circ F_{m} = F_{mn}$，$\Phi_{n} \circ F_{m} = \Phi_{nm}$。

**b)** 映射 $\boldsymbol{a} \mapsto \mathbf{V}_{n}(\boldsymbol{a}) = (\mathbf{V}_{n,r}(\boldsymbol{a}))_{r \in \mathbf{J}}$ 是 U(A) 的加法群的自同态，且有 $V_{n} \circ V_{m} = V_{nm}$。此外，$\Phi_{n} \circ V_{q}$ 当 q 不整除 n 时等于 0，当 q 整除 n 时等于 $q\Phi_{n/q}$。

**c)** 我们有 $F_{n} \circ V_{m} = d \times V_{m/d} \circ F_{n/d}$；换言之，$\mathbf{F}_{n}(\mathbf{V}_{m}(\boldsymbol{a}))$（$\boldsymbol{a} \in \mathrm{U}(A)$）是 U(A) 中 d 个都等于 $\mathbf{V}_{m/d}(\mathbf{F}_{n/d}(\boldsymbol{a}))$ 的项之和。特别地，我们有 $\mathbf{F}_{n}(\mathbf{V}_{n}(\boldsymbol{a})) = n \times \boldsymbol{a}$，且当 d = 1 时 $F_{n} \circ V_{m} = V_{m} \circ F_{n}$。

**d)** 对 U(A) 中任意的 $a, b$，我们有

$$
\begin{array}{r l} \mathbf {V} _ {n} (\boldsymbol {a}) \times \mathbf {V} _ {m} (\boldsymbol {b}) & = d \times \mathbf {V} _ {n m / d} (\mathbf {F} _ {m / d} (\boldsymbol {a}) \times \mathbf {F} _ {n / d} (\boldsymbol {b})) \\ \frac {n}{d} \times \mathbf {V} _ {n} (\boldsymbol {a} \times \mathbf {F} _ {m} (\boldsymbol {b})) & = \mathbf {V} _ {n} (\boldsymbol {a}) \times \mathbf {V} _ {n / d} (\mathbf {F} _ {m / d} (\boldsymbol {b})) \\ \frac {n}{d} \times \mathbf {V} _ {n} (\mathbf {F} _ {m} (\boldsymbol {b})) & = \mathbf {V} _ {n} (\mathbf {1}) \times \mathbf {V} _ {n / d} (\mathbf {F} _ {m / d} (\boldsymbol {b}))  . \end{array}
$$

特别地，我们有

$$
\mathbf {V} _ {n} (\boldsymbol {a}) \times \mathbf {V} _ {n} (\boldsymbol {b}) = n \times \mathbf {V} _ {n} (\boldsymbol {a} \times \boldsymbol {b}),
$$

以及

$$
\mathbf {V} _ {n} (\boldsymbol {a}) \times \mathbf {V} _ {m} (\boldsymbol {b}) = \mathbf {V} _ {n m} (\mathbf {F} _ {m} (\boldsymbol {a}) \times \mathbf {F} _ {n} (\boldsymbol {b}))
$$

当 $d=1$ 时成立（化归到 $\mathbf{A}=\mathbf{Z}[\mathbf{X},\mathbf{Y}],\mathbf{a}=\mathbf{X},\mathbf{b}=\mathbf{Y}$ 的情形，并利用 A, 第 51 页，习题 33, d) 与 A, 第 50 页，习题 28。）

## 解答

---
