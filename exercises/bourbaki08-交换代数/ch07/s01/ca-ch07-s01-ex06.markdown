## 题面

**第 6 题**

设 A 是一个整环。

**(a)** 为使除性理想 $\mathfrak{a}$ （ $\mathbf{A}$ 中的）满足 $\operatorname{div}(\mathfrak{a})$ 在 $\mathbf{D}(\mathbf{A})$ 中可逆，当且仅当 $\mathfrak{a} \colon \mathfrak{a} = \mathbf{A}$ （参看习题 5 及《代数》第 VI 章，§ 1，习题 30）。特别地，为使 $\mathfrak{a} \colon \mathfrak{a} = \mathbf{A}$ 对每个除性理想 $\mathfrak{a}$ （ $\mathbf{A}$ 的）成立，当且仅当 $\mathbf{A}$ 是完全整闭整环。

**(b)** 为使 $\mathfrak{a} \colon \mathfrak{a} = \mathbf{A}$ 对每个有限生成理想 $\mathfrak{a} \neq 0$ （ $\mathbf{A}$ 的）成立，当且仅当 $\mathbf{A}$ 是整闭的。

## 解答

**(a)** 写 $\mathfrak a^{-1}=A:\mathfrak a$，$\mathfrak a$ 为非零除性理想。若有一个逆除子由 $\mathfrak b$ 表示，则 $\mathfrak a\mathfrak b\subset A$，故 $\mathfrak b\subseteq\mathfrak a^{-1}$，而 $\mathfrak a\mathfrak b$ 的除性包为 $A$，所以 $\mathfrak a\mathfrak a^{-1}$ 的除性包也是 $A$。反之后一条件正使 $\operatorname{div}(\mathfrak a^{-1})$ 为逆。由传递子恒等式
$$
A:(\mathfrak a\mathfrak a^{-1})=(A:\mathfrak a^{-1}):\mathfrak a=\mathfrak a:\mathfrak a,
$$
这一条件等价于 $\mathfrak a:\mathfrak a=A$。

若 $A$ 完全整闭，对 $x\mathfrak a\subseteq\mathfrak a$ 取 $0\ne d\in\mathfrak a$，有 $dx^n\in A$ 对所有 $n$ 成立，故 $x\in A$。反向若 $x$ 几乎整于 $A$，则 $J=A[x]$ 是分式理想，且 $xJ\subseteq J$。取除性包得到 $x\widetilde J\subseteq\widetilde J$，因为乘以非零标量与取除性包交换。将 $\widetilde J$ 乘以公共分母化为整除性理想，应用题设传递子条件即得 $x\in A$。故 $A$ 完全整闭。

**(b)** 若 $A$ 整闭，而 $x$ 保持一个非零有限生成整理想 $\mathfrak a$，则 $\mathfrak a$ 是忠实有限 $A$-模，行列式技巧使 $x$ 整于 $A$，遂 $x\in A$。反之若 $x$ 整于 $A$，则 $A[x]$ 是有限生成分式理想，乘公共分母得非零有限生成整理想 $\mathfrak a$，且 $x\mathfrak a\subseteq\mathfrak a$。题设迫使 $x\in A$，证明整闭。

---
