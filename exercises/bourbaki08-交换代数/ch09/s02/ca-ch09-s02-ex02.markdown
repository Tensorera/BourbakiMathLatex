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

**a)** 若 $u-v\in J_j$，二项式展开给出 $u^p-v^p\in pJ_j+J_j^p\subset J_{j+1}$。迭代得到 $u^{p^r}\equiv v^{p^r}\pmod{J_{j+r}}$，这就是引理所需的估计。另外 $p^i J_j\subset J_{j+i}$。因此对两组坐标，若第 $i$ 坐标之差在 $J_j$，则其第 $n$ 幽灵分量中第 $i$ 项的差 $p^i(u_i^{p^{n-i}}-v_i^{p^{n-i}})$ 在 $J_{j+n}$。反过来，保留原命题中关于消去 $p$ 的附加条件 $pz\in J_{l+1}\Rightarrow z\in J_l$。按 $n$ 归纳，若第 $n$ 幽灵分量之差属于 $J_{j+n}$，而前 $n$ 个坐标已经模 $J_j$ 同余，就用上述估计从第 $n$ 幽灵分量的差中除去前 $n$ 项，再从 $p^n(u_n-v_n)\in J_{j+n}$ 消去 $p$，即得 $u_n-v_n\in J_j$。$n=0$ 的起始情形即首分量等于首坐标。

**b)** 这里的指数依照法文原式读作 $p^{n-i}$。取代表元，以 $p^i\widetilde a^{p^{n-i}}$ 定义 $\rho_{n,i}(a)$，其良定义性就是 a) 的估计。乘以 $x^{p^{n-i}}$ 等于把代表元乘以 $x$ 再取同一幂。乘积式在 $i+j\le n$ 时来自
$$
p^{i+j}\widetilde a^{p^{n-i}}\widetilde b^{p^{n-j}}
=p^{i+j}(\widetilde a^{p^j}\widetilde b^{p^i})^{p^{n-i-j}}.
$$
$a,b$ 若写为 $A/J_n$ 中的元素，则先取它们在 $A/J_0$ 中的像。对于 $i+j>n$，题述乘积式一般需要再假设 $p\in J_0$。在此假设下 $p^{n+1}A\subset J_n$，乘积为零，与右边的约定相符。若省去假设，取 $A=\mathbb Z$、所有 $J_j=0$、$n=i=j=1$ 及 $a=b=1$，左边为 $p^2$，右边为零。后续各题中的剩余环特征为 $p$，故具备该假设。

**c)** 多项式 $R_m$ 的幽灵分量等式为
$$
X^{p^r}+Y^{p^r}=\sum_{m=0}^r p^m R_m(X,Y)^{p^{r-m}}.
$$
取 $r=n-i$，代入代表元，将等式乘以 $p^i$ 后模 $J_n$ 即可。若 $i>n$，两边依约定均为零。

---
