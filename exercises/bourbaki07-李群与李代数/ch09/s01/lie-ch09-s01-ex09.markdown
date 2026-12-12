## 题面

**第 9 题**

设 $\mathfrak{a}$ 是一个实或复李代数，且 $G$ 是 $\operatorname{Aut}(\mathfrak{a})$ 的一个紧子群。证明 $\mathfrak{a}$ 有一个在 $G$ 下稳定的 Levi 子代数（第 I 章，§6，节 8，定义 7）（归结到 $\mathfrak{a}$ 的根基为交换的情形，并使用《积分》，第 VII 章，§3，节 2，引理 2）。

## 解答

对根基的维数归纳。若根基 \(\mathfrak r\) 不交换，其导出列的最后一个非零项 \(\mathfrak i\) 是真包含于 \(\mathfrak r\) 的特征交换理想，并被 \(G\) 保持。在 \(\mathfrak a/\mathfrak i\) 中由归纳取不变的 Levi 子代数，再取其逆像，所得子代数的根基恰为 \(\mathfrak i\)。只要交换根基的情形已证，就可在该逆像中取不变 Levi 子代数，它也补足原来的 \(\mathfrak r\)。

设根基交换，令 \(\mathfrak s=\mathfrak a/\mathfrak r\)，并由 Levi 定理选一 Lie 同态截面 \(s_0\)。其它线性截面写成 \(s_0+f\)，其中 \(f:\mathfrak s\to\mathfrak r\)；它是 Lie 同态当且仅当
\(f([x,y])=x\cdot f(y)-y\cdot f(x)\)，因为 \(\mathfrak r\) 交换。这些截面故成非空有限维仿射空间，而 \(G\) 按 \(s\mapsto g s\bar g^{-1}\) 仿射作用。以归一化 Haar 测度平均 \(s_0\) 的轨道，得到仍在该仿射空间内的不变截面。其像为所求。

---
