## 题面

**第 13 题**

设 A 是一个诺特整环，K 是其分式域，$\overline{\mathbf{A}}$ 是其整闭包，$f$ 是 A 的一个非零元素，$\mathfrak{P}$ 是 $\overline{\mathbf{A}}$ 的一个包含 $f$ 的高度为 1 的素理想，并且设 $\mathfrak{p} = \mathbf{A} \cap \mathfrak{P}$ 是这个素理想

$^{1}$ 对于每个环 B，我们将 $B_{red}$ 记为 B 关于其幂零元理想的商。

的素理想。证明 $\mathfrak{p} \in \operatorname{Ass}_{\mathbf{A}}(\mathbf{A}/f\mathbf{A})$，方法是将情形化归到 A 是以 $\mathfrak{p}$ 为极大理想的局部环，并在此假设下依次建立以下断言：a) $\mathfrak{P}$ 是除子理想（使用习题 10(c)）。

**b)** p 是除子理想（使用习题 12(f)）。

**c)** 若 $a_{1},\ldots,a_{r}$ 是 K 的非零元素，使得

$$
\mathrm{A}: \mathfrak {p} = \mathrm{A} + \sum_ {i = 1} ^ {r} \mathrm{A} a _ {i}, \quad \text { and } \quad \mathfrak {p} = \bigcap_ {i = 1} ^ {r} (\mathrm{A} \cap a _ {i} ^ {- 1} \mathrm{A})
$$

并且存在一个指标 $i$，使得 $\mathfrak{p} = \mathbf{A} \cap a_i^{-1}\mathbf{A}$。

**d)** 存在 A 的一个非零元素 g，使得 $\mathfrak{p} \in \operatorname{Ass}_{\mathbf{A}}(\mathbf{A}/g\mathbf{A})$。

**e)** $\mathfrak{p} \in \operatorname{Ass}_{\mathbf{A}}(\mathbf{A}/f\mathbf{A})$。

## 解答

在 $\mathfrak p$ 处局部化不改变 $f$ 的非零性或 $\mathfrak P$ 的高度，且相关素理想局部化的公式允许从 $A_{\mathfrak p}$ 的结论回到 $A$。故设 $\mathfrak p$ 为极大理想。

**a)–b)** 整闭包 $\overline A$ 由习题 10 是 Krull 环，故高度 $1$ 素理想 $\mathfrak P$ 为除子理想。再用习题 12 f) 的 Noether 情形，知 $\mathfrak p$ 也是除子理想。

**c)** 由于 $f\in\mathfrak p$，$A:\mathfrak p$ 是 $f^{-1}A$ 的子模，故有限生成，并包含 $A$。由双冒号公式得到 $\mathfrak p=\bigcap_i(A\cap a_i^{-1}A)$。每个交因子都包含极大理想 $\mathfrak p$，因而或等于 $\mathfrak p$，或等于 $A$；必有一个因子等于 $\mathfrak p$。

**d)** 取该 $a_i=h/g$，$h,g\in A$、$g\ne0$。理想 $\mathfrak p$ 正是 $h$ 在 $A/gA$ 中的类的零化子，而且该类不为零，故为相关素理想。

**e)** 也可直接以同一 $a_i$ 处理 $f$：因 $f\in\mathfrak p$，$fa_i\in A$，但 $fa_i\notin fA$，因为 $a_i\notin A$。该类在 $A/fA$ 中的零化子仍为 $A\cap a_i^{-1}A=\mathfrak p$。

---
