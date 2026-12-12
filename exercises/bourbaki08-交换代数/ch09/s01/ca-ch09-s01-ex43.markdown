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

**a)** 对每个因子，令 $U=-T$，计算
$$
-T\frac{d}{dT}\log(1-a_d(-T)^d)
=\sum_{j\ge1}d\,a_d^j(-T)^{dj}.
$$
这里可直接理解为对数导数，无须除整数。按习题 42(a) 取乘积，并在每次只用有限多个因子，第 $n$ 系数恰是 $\sum_{d\mid n}d\,a_d^{n/d}=\Phi_n(a)$。所以 $L E=\Phi$。在 $\mathbf Q$-代数上用 $L$ 的逆，再换 $T$ 为 $-T$ 得指数公式。

**b)** 乘积的第 $n$ 系数（按 $(-T)^n$）为 $-a_n$ 加一个只含 $a_i$（$i<n$）的整系数多项式，从而逐项唯一解出全部 $a_n$。这证明双射。

**c)** 在无整数挠泛环，$L$ 单射，因为若 $L(f)=0$ 则 $f'=0$，各正次数系数因无挠为零。由 a)、42(a) 与鬼分量的加法性，$E(a+b)=E(a)E(b)$。此为整多项式恒等式，所以特化可得一般结论。传来乘法的单位是 $E(\tau(1))=1+T$，加法单位是通常级数的 $1$。

**d)** 第一式由 $E$ 的定义，第二式由 $\tau$ 保乘法。习题 37(c) 说明乘 $\tau(a)$ 会把第 $n$ 坐标乘 $a^n$，因此在 $E$ 的乘积中等于把 $T$ 换成 $aT$，得第三式。最后一式为 $L E=\Phi$ 用于 $\tau(a)$。

**e)** 在泛环中先取 $f=\prod_{i=1}^m(1+a_iT)$，则 $\varphi(X)=\prod_{i=1}^m(X+a_iT)$。结式等于 $\prod_i\gamma(-a_iT)=\prod_i g(a_i T)$，而 d) 和分配律也说明它等于 $f*g$。这是对 $a_i$ 对称的整多项式恒等式。初等对称多项式可作为 $f$ 的一般系数，且在泛环中代入它们是单射；故恒等式下降到任意 $f$ 和 $g$ 的系数，再特化到 $A$。$m=0$ 时 $f=1$，是加法零元，乘积和首一常数多项式的结式都为 $1$。

---
