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

**a)** 对 $n\ge1$，$v_p(n!)=(n-s_p(n))/(p-1)\le n-1$，其中 $s_p(n)$ 为 $p$ 进位数字之和，故所需系数属于 $\mathbf Z_{(p)}$。原句包含 $n=0$ 时有 $p^{-1}\notin\mathbf Z_{(p)}$，实际系数只用于 $n\ge1$。对 $m\ge1$，$(nm)!/(n!(m!)^n)$ 计数把 $nm$ 个有标号元素分成 $n$ 个无顺序的 $m$ 元组块的方法，故为整数，且 $n=0$ 时取 $1$。$m=0,n\ge2$ 时表达式为 $1/n!$，不能普遍取整数。

**b)** 移位 $V$ 单射，故定义无歧义，且 $n\ge1$ 给 $V_1$ 中元素。$\mathbf Z_{(p)}$ 中的分母在 $W(A)$ 中可逆，因为其每个鬼分量（整数在 Witt 环中的像有常数鬼分量）在 $A$ 可逆；这也可由特征 $p$ 下的首坐标判据看出。

(ii)–(iv) 可在无整数挠的泛环 $W(\mathbf Z_{(p)}[\mathbf X,\mathbf Y,\mathbf Z])$ 中先证，其中变量分别表示 $V$ 的前像及标量的各坐标。由 $V(a)V(b)=pV(ab)$，
$$
m!\gamma_m(x)=x^m\quad(m\ge1,\ x\in V_1);
$$
对 $m=0$ 两侧为 $1$。因鬼映射单射，该环无整数挠，可在有理化后直接代入 $\gamma_m(x)=x^m/m!$。二项式展开给 (ii)，标量幂给 (iii)，相乘或迭代分别给 (iv) 的两式。迭代式用 $m\ge1$，这样 $\gamma_m(x)$ 属于定义域；当 $m=0$ 时 $\gamma_0(x)=1$ 一般不在定义域。所有等式已在泛环中，故可逐坐标特化到原环。

(v) 对 $n\ge1$，由 $FV=p$ 得
$$
F\gamma_n(Vx)=\frac{p^n}{n!}x^n.
$$
在特征 $p$，$px=V(Fx)$，再由 $V(F(x^n))=px^n$ 代入定义得 $\gamma_n(px)=(p^n/n!)x^n$。$n=0$ 时两式均为 $1=1$。

---
