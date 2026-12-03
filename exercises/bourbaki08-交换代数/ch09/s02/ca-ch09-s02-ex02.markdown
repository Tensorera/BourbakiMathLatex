## 题面

**第 2 题**

在 § 2 的习题中，$p$ 是一个固定的素数。若 $a$ 是环 A 的理想，则用 $a^p$ 表示由元素 $a^p$（其中 $a$ 取遍 $a$）所生成的理想。

设 A 是环，$(\mathbf{J}_{n})_{n\in\mathbb{N}}$ 是 A 的理想的一个递降序列，使得有 $pJ_{n} + J_{n}^{p} \subset J_{n+1}$（对每个 $n \in N$）。

**a)** 证明在这一假设下，§ 1, n° 1 的引理 1 与命题 1 的断言仍然成立。

**b)** 设 $i$ 与 $n$ 是两个正整数。当 $i \leqslant n$ 时，从 A 到 A 的映射 $x \mapsto p^i x^{p^n - i}$ 通过过渡到商定义了一个映射

$$
\rho_ {n, i} ^ {\mathbf {A}}: \mathrm{A} / \mathrm{J} _ {0} \rightarrow \mathrm{A} / \mathrm{J} _ {n}.
$$

当 $i > n$ 时，令 $\rho_{n,i}^{\mathbf{A}} = 0$。对 $x \in \mathrm{A} / \mathrm{J}_n$ 与 $a \in \mathrm{A} / \mathrm{J}_0$，有 $x^{p^{n - i}} \rho_{n,i}^{\mathbf{A}}(a) = \rho_{n,i}^{\mathbf{A}}(\overline{x} a)$，其中 $\overline{x}$ 是 $x$ 在 $\mathrm{A} / \mathrm{J}_0$ 中的像。若 $j$ 是正整数，且 $a, b$ 是 $\mathrm{A} / \mathrm{J}_n$ 的两个元素，则有

$$
\rho_ {n, i} ^ {\mathbf {A}} (a) \rho_ {n, j} ^ {\mathbf {A}} (b) = \rho_ {n, i + j} ^ {\mathbf {A}} \left(a ^ {p ^ {j}} b ^ {p ^ {i}}\right).
$$

**c)** 设 $(\mathbf{R}_{n})_{n\in\mathbf{N}}$ 是第 42 页习题 3 中构造的多项式序列。设 n 与 i 是两个正整数，a 与 b 是 $A/J_{0}$ 的两个元素。于是在 $A/J_{n}$ 中有等式

$$
\rho_ {n, i} ^ {\mathrm{A}} (a) + \rho_ {n, i} ^ {\mathrm{A}} (b) = \sum_ {m = 0} ^ {n - i} \rho_ {n, i + m} ^ {\mathrm{A}} (\mathrm{R} _ {m} (a, b)).
$$

## 解答

---
