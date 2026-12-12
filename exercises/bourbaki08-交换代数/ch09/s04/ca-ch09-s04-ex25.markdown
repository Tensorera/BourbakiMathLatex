## 题面

**第 25 题**

设 A 是一个诺特整环，X 是拓扑空间 $\operatorname{Spec}(A)$，Nor(X) 是 X 中的点 $\mathfrak{p}$ 的集合，这些点满足局部环 $A_{\mathfrak{p}}$ 是整闭的。（如果 A 的整闭包是有限 A-代数，则 Nor(X) 在 X 中是开的，参见 V，§ 1，第 5 号，推论 5。）

令 $f$ 是 A 的一个非零元素，使得环 $\mathbf{A}[f^{-1}]$ 是整闭的。

**a)** 若 A 的一个素理想 p 不包含 f，则 p 属于 Nor(X)。

**b)** 设 E 是 A 的素理想 $\mathfrak{p}$ 的集合，这些素理想与 A/fA 相关联，其中或者高度为 > 1，或者高度为 1 且 $A_{\mathfrak{p}}$ 不是正则的。则有

$$
\operatorname{Nor} (X) = X - \bigcup_ {\mathfrak {p} \in E} V (\mathfrak {p}).
$$

（使用第 79 页习题 4 和 5。）

**c)** Nor(X) 在 X 中是开的。

## 解答

**a)** 对 $f\notin\mathfrak p$，$A_{\mathfrak p}$ 是整闭环 $A[1/f]$ 的局部化，故整闭。

**b)** 若 $\mathfrak q\supset\mathfrak p\in E$ 且 $A_{\mathfrak q}$ 整闭，则在高度 $1$ 处继续局部化必须正则；同时整闭的 $A_{\mathfrak q}$ 没有 $A_{\mathfrak q}/fA_{\mathfrak q}$ 的嵌入相关素理想（习题 3）。由相关素理想局部化公式，这两点分别排斥 $\mathfrak p$ 属于 $E$ 的两种情形。因此 $\mathfrak q$ 不正规。

反过来，若 $\mathfrak q$ 不包含 $E$ 中任何素理想，记 $R=A_{\mathfrak q}$。每个 $R/fR$ 的相关素理想 $\mathfrak r$ 都是高度 $1$，且 $R_{\mathfrak r}$ 是 DVR。对 $R$ 的分式域中任一整元 $z$，因 $R[1/f]$ 正规，可写 $z=a/f^n$。$a\in f^nR_{\mathfrak r}$ 对所有以上的 $\mathfrak r$ 成立。$R/f^nR$ 的相关素理想集合与 $R/fR$ 相同，因为按 $f$ 的幂滤过的各层均同构于 $R/fR$，最后一层还作为子模嵌入。由习题 5 b) 得 $a\in f^nR$，所以 $z\in R$，即 $R$ 整闭。

**c)** $A/fA$ 的相关素理想有限，故右式为有限个闭集的并的补集。

---
