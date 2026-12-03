## 题面

**第 7 题**

设 A 为诺特环，$\mathcal{F} = (\mathcal{F}_i)_{i\in \mathbf{Z}}$ 为 A 的递减滤过，使得 $\mathcal{F}_0 = \mathbf{A}$、$\mathcal{F}_1 \neq \mathbf{A}$，且 A-代数 $\mathbf{B} = \sum_{i=1}^{\infty} \mathcal{F}_i v^{-i}$ 是有限型的。

我们拟证明 $\dim(B) = \dim(A) + 1$，并利用这一事实推广 § 6, no. 3, 命题 5 的推论。将使用前面两个习题的结果。

**a)** 设 M 为 B 的极大理想。证明有

$$
\operatorname{ht} (\mathfrak {M}) \leqslant \dim (\mathrm{A}) + 1,
$$

并由此推出不等式

$$
\dim (\mathbf {B}) \leqslant \dim (\mathbf {A}) + 1.
$$

**b)** 利用 A[v]-模 A[v, $v^{-1}$ ]/A[v] 的每个元素都被 v 的某个幂消去这一事实，证明有

$$
\dim (\mathrm{A} [ v, v ^ {- 1} ]) = \dim (\mathrm{A} [ v ]) = \dim (\mathrm{A}) + 1,
$$

并推出 $\dim(\mathbf{B}) \geqslant \dim(\mathbf{A}) + 1$，从而最终有 $\dim(\mathbf{B}) = \dim(\mathbf{A}) + 1$（可以使用环 $\mathbf{A}[v, v^{-1}]$ 是 $\mathbf{B}$ 的分式环这一事实）。c) 证明 $\mathbf{B}$ 的极小素理想是如下形式的理想：

$$
\sum_ {i \in \mathbf {Z}} \left(\mathfrak {p} \cap \mathcal {F} _ {i}\right) v ^ {- i}
$$

其中 p 是 A 的极小素理想。

**d)** 证明 $v\mathbf{B} \neq \mathbf{B}$，且 $v$ 不属于 B 的任何极小素理想。推出不等式 $\dim(\mathbf{B}/v\mathbf{B}) \leqslant \dim(\mathbf{A})$（可以使用 § 1 及 § 3, no. 3, 命题 4 的推论 1）。

**e)** 现在假设 A 存在包含 $\mathcal{F}_1$ 的极大理想 m，且 ht(m) = dim(A)。证明在此情形下有 dim(B/vB) ≥ dim(A)，因而 dim(B/vB) = dim(A)。（可以归约到 A 为极大理想 m 的局部环的情形，证明由 v 和 $\sum_{i\in\mathbf{Z}}(\mathcal{F}_i\cap m)v^{-i}$ 生成的 B 的理想 M 是高度为 dim(A) + 1 的 B 的极大理想，并在 M 处局部化 B。）

**f)** 若 A 为诺特局部环，且 F 为 A 的递减滤过，使得 $F_{0} = A$、$F_{1} \neq A$，则有等式

$$
\dim (\operatorname{gr} (A)) = \dim (A).
$$

## 解答

---
