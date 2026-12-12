## 题面

**第 37 题**

设 A 是一个环。

**a)** 设 $m \in \mathbf{J}$。对 U(A) 的每个元素 $\boldsymbol{a} = (a_n)_{n \in \mathbf{J}}$，我们有

$$
\boldsymbol {a} = \left(a _ {1}, \dots , a _ {m}, 0, \dots , 0, \dots\right) + \underbrace {\left(0 , \dots , 0 , \right.} _ {m \text {   terms }}, a _ {m + 1}, a _ {m + 2}, \dots).
$$

**b)** 我们给 U(A) 赋以乘积拓扑，即 A $^{J}$ 上由每个因子上的离散拓扑所诱导的乘积拓扑。这使 U(A) 成为一个豪斯多夫的完备拓扑环。

**c)** U(A) 的元素有时称为无限长维特向量。我们以 $\tau_{\mathbf{A}}$（或 $\tau$）表示把 $a \in \mathbf{A}$ 映到 $(a, 0, ..., 0) \in \mathrm{U}(\mathbf{A})$ 的、从 A 到 U(A) 中的映射。设 $a, b$ 是 A 的两个元素，$x = (x_n)_{n \in \mathbf{J}}$ 是 U(A) 的一个元素。

**(i)** 我们有下列公式

$$
\tau (a b) = \tau (a) \times \tau (b), \quad \tau (a) \times x = \left(a ^ {n} x _ {n}\right) _ {n \in J},
$$

$$
\Phi (\tau (a)) = (a ^ {n}) _ {n \in \mathbf {J}},
$$

$$
\mathrm{F} _ {n} (\tau (a)) = \tau (a ^ {n}) \quad \text { for every } \quad n \in \mathbf {J}.
$$

**(ii)** 通项为 $V_{n}\tau(x_{n})$ 的级数在 U(A) 中收敛，其和为 x。

## 解答

**a)** 在无挠泛环比较鬼分量：$\Phi_n$ 对唯一的坐标分块逐项相加，故分块右端经 $\Phi$ 与左端相同；再特化。

**b)** 每个输出坐标的环运算用有限个输入坐标，故按乘积拓扑连续且 Hausdorff。细说完备性，限制到 $1,\ldots,m$ 是环商，因为计算其中坐标只需其因子。其核形成零邻域基，而 $U(A)$ 是这些离散环商的逆极限。因此任一加法 Cauchy 网的截断各自最终稳定，并由相容性给极限，故完备。

**c)(i)** $\Phi_n(\tau(a))=a^n$。若第 $j$ 个坐标改成 $a^j x_j$，其第 $n$ 鬼分量成为 $a^n\Phi_n(x)$，正是 $\tau(a)x$ 的鬼分量。又 $\tau(a)\tau(b)$ 与 $\tau(ab)$ 有同一鬼分量；$F_n(\tau(a))$ 与 $\tau(a^n)$ 的第 $j$ 鬼分量均为 $a^{nj}$。在泛环由单射得各式，继而特化。

**(ii)** $V_n\tau(x_n)$ 只在第 $n$ 个坐标非零，值 $x_n$。有限部分和的鬼像等于对应坐标保留、其余置零的鬼像（直接按因子分组），故在泛环且在特化后与该截断向量相等。于是部分和在乘积拓扑趋于 $x$。

---
