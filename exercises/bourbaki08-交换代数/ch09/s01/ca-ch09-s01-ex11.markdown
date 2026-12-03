## 题面

**第 11 题**

在习题 1 至 27 中，p 表示一个固定的素数。若 A 是一个环，则维特向量环 W(A) 指的是依附于素数 p 的那个维特向量环。

设 A 是特征 p 的环。

**a)** 设 $n \in \mathbf{N}$；证明有 $p^{n-1}/n! \in \mathbf{Z}_{(p)}$。证明 $(nm)!/n!(m!)^n$ 是整数，其中 $n, m$ 取自 $\mathbf{N}$。

**b)** 对 $n \in \mathbf{N}$，设 $\gamma_{n}: \mathrm{V}_{1}(\mathrm{A}) \to \mathrm{W}(\mathrm{A})$ 为由下式定义的映射：

$$
\begin{array}{l l} \gamma_ {n} (\mathrm{V} x) = 1 & \text { if } n = 0, \\ \gamma_ {n} (\mathrm{V} x) = (p ^ {n - 1} / n!) \mathrm{V} (x ^ {n}) & \text { if } n \geqslant 1. \end{array}
$$

**(i)** 证明我们有 $\gamma_{n}(x)\in\mathbf{V}_{1}(\mathbf{A})$（当 $n\geqslant 1$ 且 $x\in\mathbf{V}_{1}(\mathbf{A})$ 时）。

**(ii)** 对 $x, y \in \mathbf{V}_1(\mathbf{A})$ 与 $n \in \mathbf{N}$，有

$$
\gamma_ {n} (x + y) = \sum_ {i = 0} ^ {n} \gamma_ {i} (x) \gamma_ {n - i} (y).
$$

**(iii)** 对 $\lambda \in \mathbf{W}(\mathbf{A}), x \in \mathbf{V}_1(\mathbf{A}), n \in \mathbf{N}$，有

$$
\gamma_ {n} (\lambda x) = \lambda^ {n} \gamma_ {n} (x).
$$

**(iv)** 对 $x \in \mathbf{V}_1(\mathbf{A})$ 与 $n, m$（属于 $\mathbf{N}$），有

$$
\gamma_ {n} (x) \gamma_ {m} (x) = \binom {m + n} {n} \gamma_ {n + m} (x)
$$

以及

$$
\gamma_ {n} (\gamma_ {m} (x)) = \frac {(n m) !}{n ! (m !) ^ {n}} \gamma_ {n m} (x).
$$

**(v)** 我们有 $\mathrm{F}\gamma_{n}(\mathrm{V}x) = (p^{n}/n!)x^{n}$ 与 $\gamma_{n}(px) = (p^{n}/n!)x^{n}$，其中 $x \in \mathbf{W}(\mathbf{A})$。

## 解答

---
