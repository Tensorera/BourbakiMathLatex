## 题面

**第 11 题** ¶

(a) 设 A 是局部整闭整环，m 是它的极大理想，K 是它的分式域，K' 是 K 的有限 Galois 扩张，A' 是 A 在 K' 中的整闭包，m' 是 A' 的位于 m 之上的一个极大理想，B = $\mathbf{A}^{\mathbb{Z}}(\mathfrak{m}')$ 是它的分解环，n = m' ∩ B。对每个整数 k > 0，有 B = A + n\^{}k（按命题 4 的方式进行论证）。此外，存在 $\mathbf{K}^{\mathbf{Z}}$（B 的分式域）的一个本原元 z 使得 z ∈ n；由此推出 n ∩ A[z] = mA[z]。

**(b)** 证明：对每个整数 $k$，有 $\mathfrak{m}^k\mathrm{B}_{\mathfrak{n}} \cap \mathrm{A} = \mathfrak{m}^k$。（若 $x \in \mathfrak{m}^k\mathrm{B}_{\mathfrak{n}} \cap \mathrm{A}$，注意存在 $t \in \mathrm{A}[z]$（其中 $z$ 如 (a) 中所定义），使得 $t \notin \mathfrak{n}$ 且 $tx \in \mathfrak{m}^k\mathrm{A}[z]$；记 $t = t_0 + t_1z + \dots + t_{r-1}z^{r-1}$（其中 $r$ 是次数 $[\mathbf{K}^{\mathbf{Z}}: \mathbf{K}]$），由此推出 $t_0x \in \mathfrak{m}^k$ 且 $t_0 \notin \mathfrak{m}$。）

**(c)** 现在设 $\mathbf{K}'$ 是 $\mathbf{K}$ 的任意 Galois 扩张。保持与上面相同的记号，证明仍有 $\mathbf{B} = \mathbf{A} + \mathfrak{n}^k$ 与 $\mathfrak{m}^k\mathrm{B}_{\mathfrak{n}} \cap \mathbf{A} = \mathfrak{m}^k$（注意 $\mathbf{A}^{\mathbb{Z}}(\mathfrak{m}')$ 的每个元素都包含在 $\mathfrak{m}' \cap \mathbf{C}$ 的分解环中，其中 $\mathbf{C}$ 是 $\mathbf{A}$ 在 $\mathbf{K}'$ 的一个有限 Galois 子扩张中的整闭包）。

**(d)** 在 (c) 的假设下，证明：若 A 是 Noether 的，则 $B_{n}$ 亦然。（注意 $B_{n}$ 关于 m-进拓扑的 Hausdorff 完备化依 (c) 可等同于 A 的完备化 $\hat{A}$；若 $\phi: B_{n} \rightarrow \hat{A}$ 是

典范同态，证明：对每个理想 $a$（$B_n$ 中的任意理想），有 $\phi(a\hat{A}) = a$，为此利用 $\hat{A}$ 中每个理想都是有限生成的这一事实，从而 $a\hat{A}$ 由 $a$ 的有限多个元素生成，于是化归为 $K'$ 是 $K$ 的有限扩张的情形。）

## 解答

---
