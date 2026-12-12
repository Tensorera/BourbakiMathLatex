## 题面

**第 16 题**

设 A 为诺特环。Spec(A) 的奇异轨迹记为 Sing(A)，它是满足 $p \in \text{Spec}(A)$ 且 $A_p$ 不是正则环的 p 的集合。置

$$
\operatorname{Reg} (\mathrm{A}) = \operatorname{Spec} (\mathrm{A}) - \operatorname{Sing} (\mathrm{A}).
$$

证明下列条件等价：

**(i)** 对 A 的每个商环 B，Reg(B) 在 Spec(B) 中是开集。

**(ii)** 对 A 的每个整环商环 B，Reg(B) 都是 Spec(B) 的非空开子集。

**(iii)** 对 A 的每个整环商环 B，Reg(B) 都含有 Spec(B) 的一个非空开子集。

（为证明 (i) $\Rightarrow$ (ii)，注意 $(0)\in\mathrm{Reg}(\mathbf{B})$。为证明 (iii) $\Rightarrow$ (i)，证明对于每个 $\mathfrak{p}\in\mathrm{Spec}(\mathbf{A})$，使得 $\mathrm{V}(\mathfrak{p})\cap\mathrm{Reg}(\mathbf{A})\neq\emptyset$，环 $\mathbf{A}_{\mathfrak{p}}$ 是正则环（p.94, 习题 5）。使用 (iii) 并构造完全相交序列，证明 $\mathrm{V}(\mathfrak{p})\cap\mathrm{Reg}(\mathbf{A})$ 含有 $\mathrm{V}(\mathfrak{p})$ 的一个非空开子集。使用习题 15 得出结论。）

## 解答

(i) 推出 (ii)，因为整环的零素理想的局部化是域；(ii) 推出 (iii) 显然。设 (iii) 成立，并令 $C$ 为 $A$ 的任一商环。所有 $C$ 的整商环仍满足 (iii)。

设不可约闭集 $V(\mathfrak p)\subset\operatorname{Spec}C$ 遇到正则区，取一处正则点 $\mathfrak q\supseteq\mathfrak p$。$C_{\mathfrak p}$ 是 $C_{\mathfrak q}$ 的进一步局部化，故由习题 5 正则。取 $x_1,\ldots,x_d\in\mathfrak p$，使它们在 $C_{\mathfrak p}$ 中是一组正则坐标。可缩小到某个 $D(s)$（$s\notin\mathfrak p$），使 $\mathfrak p C_s=(x_1,\ldots,x_d)$，且 $x_1,\ldots,x_d$ 在 $C_s$ 上逐项非零因子。前者是因为 $\mathfrak p/(x_1,\ldots,x_d)$ 有限生成且在 $\mathfrak p$ 处为零；后者同理，对各个乘 $x_i$ 的核应用这一事实。

由 (iii)，$\operatorname{Spec}(C/\mathfrak p)=V(\mathfrak p)$ 有非空正则开集。它与 $D(s)\cap V(\mathfrak p)$ 的交仍非空，因两者都包含泛点。对交中的每个 $\mathfrak p'\supseteq\mathfrak p$，局部环 $C_{\mathfrak p'}/\mathfrak p C_{\mathfrak p'}$ 正则，而 $\mathfrak p C_{\mathfrak p'}$ 由正则序列生成。于是 $C_{\mathfrak p'}$ 正则：余环维数比原环小 $d$，并且提升余环坐标后加上 $d$ 个 $x_i$ 可生成原极大理想，故原嵌入维数至多其维数。这样在任一遇到正则区的不可约闭集中已找到其中的非空正则开集。习题 15 应用于 $\operatorname{Spec}C$，即得 $\operatorname{Reg}(C)$ 开。

---
