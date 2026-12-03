## 题面

**第 43 题**

设 E: U(A) → Λ(A) 是由下式定义的映射

$$
\mathrm{E} (\boldsymbol {a}) = \prod_ {n \in \mathbf {J}} (1 - a _ {n} (- \mathrm{T}) ^ {n})
$$

（对 $a \in \mathrm{U}(\mathrm{A})$）。

**a)** 证明图的交换性。

![原书插图](../../../../ConvertedLatex%28CH%29/08CommutativeAlgebra_ch8-ch9%28%E6%B3%95%E6%96%87%29/images/part001_4add4456.jpg)

由此推出，若 A 是一个 Q -代数，则

$$
\prod_ {n \in \mathbf {J}} (1 - a _ {n} \mathrm{T} ^ {n}) = \exp \left(- \sum_ {n \in \mathbf {J}} (\Phi_ {n} (\boldsymbol {a}) / n) \mathrm{T} ^ {n}\right)
$$

（对每个 $a \in \mathrm{U}(\mathrm{A})$）。

**b)** 证明 E 是双射。（若令 $\prod_{n\in J}(1 - a_n(-T)^n) = \sum_{n\geqslant 0}c_n(a)(-T)^n$，则只需对多项式族 $c_{n}(\mathbf{X})$（$\mathbf{Z}[\mathbf{X}]$ 中的多项式）应用 A, 第 51 页，习题 33, a)。）

**c)** 我们给 $\Lambda(A)$ 赋以使 E 成为环同构的唯一环结构。证明 $\Lambda(A)$ 的加法就是级数的乘法，其单位元为 1。环 $\Lambda(A)$ 的乘法记作 $(f,g)\mapsto f*g$，由下列公式定义

$$
\mathrm{E} (\boldsymbol {a} \times \boldsymbol {b}) = \mathrm{E} (\boldsymbol {a}) * \mathrm{E} (\boldsymbol {b})
$$

（对任意的 $a, b \in \mathrm{U}(\mathrm{A})$）；它的单位元是 $1 + T$。

**d)** 设 $\tau : \mathrm{A} \to \mathrm{U}(\mathrm{A})$ 是 A, 第 53 页，习题 37, c) 中定义的映射。我们有

$$
\begin{array}{c} \mathrm{E} (\tau (a)) = 1 + a \mathrm{T} \\ (1 + a \mathrm{T}) * (1 + b \mathrm{T}) = 1 + a b \mathrm{T} \\ (1 + a \mathrm{T}) * f (\mathrm{T}) = f (a \mathrm{T}) \\ \mathrm{L} (1 + a \mathrm{T}) = (a ^ {n}) _ {n \in \mathbf {J}} \end{array}
$$

（对任意 $a, b$（在 $\mathbf{A}$ 中）与 $f(\mathbf{T})$（在 $\Lambda(\mathbf{A})$ 中））。

**e)** 设 $f$ 与 $g$ 是 $\Lambda(A)$ 的两个元素，它们都是 $T$ 的多项式，并设 $m$ 为 $f$ 的次数。令

$$
\varphi (\mathrm{X}) = \mathrm{X} ^ {m} f (\mathrm{T} / \mathrm{X})
$$

以及

$$
\gamma (\mathrm{X}) = g (- \mathrm{X}).
$$

它们是系数在 A$[\mathrm{T}]$ 中的 X 的多项式；$\varphi$ 是首一的，且 $f*g$ 是结式 $\operatorname{res}(\varphi, \gamma)$——多项式 $\varphi$ 与 $\gamma$ 的结式（参见 A, IV, 第 75 页）。

（可以从公式

$$
(1 + a \mathrm{T}) * g = g (a \mathrm{T}),
$$

出发，对 $A = \mathbf{Z}[X_{1}, \ldots, X_{m}]$ 且 $f = \prod_{i=1}^{m} (1 + X_i \mathrm{T})$ 的情形推出结果，再从那里过渡到一般情形。）

## 解答

---
