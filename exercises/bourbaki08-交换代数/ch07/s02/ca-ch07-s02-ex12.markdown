## 题面

**第 12 题** ¶

设 A 为整环，K 为其分式域。证明下列性质彼此等价：

$(\alpha)$ 对 A 的每个素理想 $\mathfrak{p}$，局部环 $A_{\mathfrak{p}}$ 都是赋值环。

(β) 对 A 的每个极大理想 m，局部环 $A_{m}$ 都是赋值环。

A 中每个有限生成理$\neq0$想  都是可逆的（因而有限$\neq0$生成分式理想  构成一个群）。

(δ) 每个无挠有限生成 A-模都是投射模。

(ε) 对所有 $x \in \mathbf{K}$，分式理想 $\mathbf{A} + \mathbf{A}x$ 都是可逆的。

(ζ) 对所有 $x \neq 0$ 的 $\mathbf{K}$ 中元素，存在 $y \in \mathbf{K}$，使 $y \equiv 0 \pmod{1}$、$y \equiv 0 \pmod{x}$ 且 $y \equiv 1 \pmod{1 - x}$。

$(\eta)$ 若 A 的理想有限族为 $(a_{i})$，则同余方程组 $x \equiv c_{i} \pmod{a_{i}}$ 有解的充要条件是对每一对指标 i、j 都有 $c_{i} \equiv c_{j} \pmod{(a_{i} + a_{j})}$（“中国剩余定理”）。

(θ) 若 $a, b, c$ 是三个 $A$ 的理想，则 $a \cap (b + c) = a \cap b + a \cap c$。

**(ι)** (ι) 若 $a, b, c$ 是三个 $A$ 的理想，则 $a + (b \cap c) = (a + b) \cap (a + c)$。

**(κ)** (κ) A 是整闭的，且 A 的每个有限生成理想都是除性的。

(λ) A 是整闭的，并且对属于 $z \neq 0$$\mathbf{K}$) A $x, y$$\mathbf{A}$) A$z = x + yz^2$ 是整闭的，并且对属于  的 ，存在属于  的 ，使 。

(μ) A 是整闭的，并且若 a、b、c 是三个有限生成分式理想 $\neq0$，关系 ab = ac 蕴含 b = c。

**(v)** 对每个有限生成 A-模 M，M 的挠子模是 M 的直和因子。

(σ) 每个满足 A ⊂ B ⊂ K 的环 B 都是整闭整环。

于是称 A 为 Prüfer 整环（或 Prüferian 整环）。

（证明 $(\alpha)$、$(\beta)$、$(\gamma)$ 和 $(\delta)$ 的等价性，使用第二章 § 5 第 2 节定理 1 和第 6 节定理 4。为证明 $(\varepsilon)$ 蕴含 $(\gamma)$，使用整环中三个分式理想之间的恒等式 $(a + b)(b + c)(c + a) = (a + b + c)(ab + bc + ca)$。为证明 $(\zeta)$ 蕴含 $(\eta)$，对 $a_i$ 的个数作归纳。$(\eta)$、$(\theta)$ 和 $(\iota)$ 的等价性已在代数第六章 § 1 习题 25 中证明。证明 $(\lambda)$ 蕴含 $(\varepsilon)$：注意 $(\lambda)$ 蕴含关系

$$
x (\mathbf {A} + \mathbf {A} z) \subset z (\mathbf {A} + \mathbf {A} z),
$$

使用§ 1 的习题 6 (b)，并注意

$$
(\mathbf {A} + \mathbf {A} z) (\mathbf {A} y + \mathbf {A} x / z) = \mathbf {A}.
$$

证明 $(\mu)$ 蕴含 $(\lambda)$，注意恒有

$$
z (\mathrm{A} + \mathrm{Az}) \subset (\mathrm{A} + \mathrm{Az} ^ {2}) (\mathrm{A} + \mathrm{Az}).
$$

证明 $(\kappa)$$(\lambda)$ 蕴含 ，注意每个分式$A t$$A$$A z^2$明  $A z$蕴$(\nu)$$(\gamma)$ 蕴含 ，注意每个分式主理$\mathfrak{a} \neq 0$$A$明  蕴含 $c \in \mathfrak{a}(A: \mathfrak{a})$，注意每个$\mathfrak{b} = c \mathfrak{a}$$(\sigma)$$(\beta)$ 蕴含 ，注$A$意每$z \in K - A$$z^{-1} \in A$蕴含 ，注意每个分$z \in A[z^2]$式主理想  都包含  和 ，也包含 。为证明  蕴含 ，对非零有限生成整理想  的 ，取非零元素 ，并对理想  应用第一节习题 32。为证明  蕴含 ，将问题化为  是局部环的情形，取 ，证明 ，注意该假设蕴含 。

## 解答

---
