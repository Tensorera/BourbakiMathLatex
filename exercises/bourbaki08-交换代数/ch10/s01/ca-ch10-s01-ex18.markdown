## 题面

**第 18 题**

设 A 为 Noether 环，J 为 A 的理想，M 与 N 为有限生成 A-模，且 $\operatorname{prof}_{\mathrm{A}}(J;N)\geqslant2$ 。

**a)** 证明不等式 $\mathrm{prof}_{\mathrm{A}}(\mathrm{J};\mathrm{Hom}_{\mathrm{A}}(\mathrm{M},\mathrm{N}))\geqslant 2$ （考虑 J 中的一个 N-正则序列 $(x,y)$ ）。

**b)** 假设 $\mathrm{prof}_{\mathrm{A}}(\mathrm{J};\mathrm{Hom}_{\mathrm{A}}(\mathrm{M},\mathrm{N}))\geqslant 3$ 。证明我们有 $\mathrm{prof}_{\mathrm{A}}(\mathrm{J};\mathrm{Ext}_{\mathrm{A}}^{1}(\mathrm{M},\mathrm{N}))\geqslant 1$ （考虑与 J 的一个 N-正则元素相伴随的扩张模的正合列）。

## 解答

**a)** 取 $J$ 中的 $N$-正则序列 $x,y$。乘 $x$ 在 $H=\operatorname{Hom}(M,N)$ 上单射，而且 $H/xH$ 嵌入 $\operatorname{Hom}(M,N/xN)$。该目标上 $y$ 单射，故 $x,y$ 为 $H$-正则序列。

**b)** 写 $E=\operatorname{Ext}^1(M,N)$，由 $x$ 的短正合列得到
$$
0\to H/xH\to \operatorname{Hom}(M,N/xN)\to (0:_E x)\to0.
$$
第一项相对 $J$ 深度至少二，由假设及正则元公式。第二项上 $y$ 单射，故其相对深度至少一。对此列用 $\operatorname{Hom}(A/J,-)$ 的长正合列，得 $(0:_E x)$ 中没有非零被 $J$ 杀掉的元素。$x\in J$，所以 $E$ 中也没有，结论成立。

---
