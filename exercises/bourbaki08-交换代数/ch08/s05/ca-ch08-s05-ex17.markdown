## 题面

**第 17 题**

设 $\rho: A \to B$ 为整诺特环的单同态，使 $B$ 成为有限型 $A$-模。

**a)** 假设 $\operatorname{Reg}(\mathbf{B})$ 含有 $\operatorname{Spec}(\mathbf{B})$ 的一个非空开子集。证明 $\operatorname{Reg}(\mathbf{A})$ 含有 $\operatorname{Spec}(\mathbf{A})$ 的一个非空开子集（使用 II, § 5, no. 1, 命题 2 的推论，归约到 $\mathbf{B}$ 在 $\mathbf{A}$ 上平坦的情形；然后在 $\mathbf{B}$ 为正则环的情形，对适当的元素 $x \in \mathbf{A}$ 局部化。使用习题 14, a) 得出结论。）

**b)** 假设 $\operatorname{Reg}(\mathbf{A})$ 含有 $\operatorname{Spec}(\mathbf{A})$ 的一个非空开子集，且 $\mathbf{K}'$（$\mathbf{B}$ 的分式域）是 $\mathbf{K}$（$\mathbf{A}$ 的分式域）的可分扩张。证明 $\operatorname{Reg}(\mathbf{B})$ 含有 $\operatorname{Spec}(\mathbf{B})$ 的一个非空开子集。（取 $\mathbf{Z} \in \mathbf{K}'$ 使得 $\mathbf{K}' = \mathbf{K}(\mathbf{Z})$（A, V, p.39），令 $\mathrm{P}(\mathrm{X}) \in \mathrm{K}[\mathrm{X}]$ 为 Z 的最小多项式。用 A 中适当的元素 f 将 A 替换为环 $A_{f}$，证明可以归约到证明 Spec(B) 在下列情形中具有所要求的性质：

$\alpha)$ $\mathbf{Z}\in \mathbf{B}$ 且 A 为正则环；

$\beta)$ 有 $\mathrm{P}(\mathrm{X})\in \mathrm{A}[\mathrm{X}]$；

$\gamma)$ 有 $\mathbf{B} = \mathbf{A}[\mathbf{X}] / (\mathbf{P}(\mathbf{X}))$（II, § 5, no. 1, 命题 2）；

δ) P'(Z) 在 B 中可逆（注意 P'(Z) ≠ 0 在 K' 中，因为 K' 在 K 上可分。然后使用 II, § 5, no. 1, 命题 3 的推论）。

证明在此情形下，对于 A 的每个极大理想 m，B/mB 是一个平展 (A/m)-代数（A, V, p. 32），因而是正则环。使用习题 14, b) 得出结论。

## 解答

**(a)** 设 $0\ne b\in B$ 且 $D(b)$ 全部正则。存在 $0\ne a\in A\cap bB$：对 $b$ 在 $\operatorname{Frac}A$ 上的最小多项式清除分母，移项取其非零常数系数即可。则 $b$ 在 $B_a$ 中可逆，故 $B_a$ 正则。又用泛自由性，进一步局部化 $A$ 于一个非零元素可使有限 $A$-模 $B$ 自由。该自由模秩为正，因为包含底环。于是所得 $A'$ 到 $B'$ 忠实平坦。由习题 14(a)，$A'$ 正则，给出 $\operatorname{Spec}A$ 的非空正则主开集。

**(b)** 令 $F=\operatorname{Frac}A$、$L=\operatorname{Frac}B$，由原始元定理写 $L=F(z)$，以 $P$ 为 $z$ 的首一最小多项式。因为 $B$ 在 $A$ 上有限，$F\otimes_A B=L$（有限维整 $F$-代数为域）。因此倒置 $A$ 中一个非零元素后可令 $z\in B$，同时可清除 $P$ 的系数分母。进一步局部化可取 $A$ 正则，并使 $B=A[z]$：用 $z$ 的幂表出 $B$ 的有限生成元再清分母。于是 $B\simeq A[X]/(P)$，因为对首一 $P$ 作除法而余式在 $F[X]$ 中只能为零。又 $P'(z)\ne0$（可分性），可如 (a) 再倒置 $A$ 中非零元素使 $P'(z)$ 可逆。

所得 $B$ 在 $A$ 上有限自由，且对每个 $\mathfrak p$，纤维为 $\kappa(\mathfrak p)[X]/(\bar P)$。导数在纤维代数中可逆说明 $\bar P$ 没有重因子，故纤维是有限多个可分域的直积，正则。应用习题 14(b) 的平坦局部判据得 $B$ 正则，因而原 $\operatorname{Spec}B$ 有非空正则开集。

---
