## 题面

**第 16 题** ¶

令 A 为整环，K 为其分式域。称 A 的赋值维数为实数 $\dim_{\mathrm v}(\mathrm A)$，它表示为 $\sup_{A \subset V \subset K} \dim(V)$，其中 V 遍历 K 中包含 A 的赋值环集合

**a)** 证明有 $\dim(\mathrm A) \leqslant \dim_{\mathrm v}(\mathrm A)$（习题 11）。

**b)** 若 A 是 Prüfer 环（VII, § 2, 习题 12），证明有 $\dim(\mathrm A) = \dim_{\mathrm v}(\mathrm A)$。

**c)** 证明对于所有 $m \in \mathbf{N}$，都有

$$
\dim_ {\mathbf {v}} (\mathrm{A} [ \mathrm{X} _ {1},..., \mathrm{X} _ {m} ]) = \dim_ {\mathbf {v}} (\mathrm{A}) + m.
$$

（注意赋值环是 Prüfer 环，并将使用 b) 及习题 6，第~84页。）

**d)** 证明若有 $\dim_{\mathrm v}(\mathrm A) = s < \infty$，则对于每个整数 $m \geqslant s - 1$，有等式

$$
\dim (\mathrm{A} [ \mathrm{X} _ {1},..., \mathrm{X} _ {m} ]) = m + s.
$$

**e)** 令 $s \in \mathbf{N}$。证明 $\dim_{\mathrm{v}}(\mathbf{A}) = s$ 当且仅当 $\dim(\mathbf{A}[\mathbf{X}_1, ..., \mathbf{X}_s]) = 2s$（使用 $d$ ) 以及习题 13 和 14）。

推出对于每个整诺特环 A，都有 $\dim(\mathrm{A}) = \dim_{\mathrm{v}}(\mathrm{A})$。

## 解答

**(a)** 由习题 11，$A$ 中的每条有限素链可在一个包含 $A$ 的赋值环中实现。对链长取上确界，即得 $\dim A\le\dim_{\rm v}A$。

**(b)** 设 $A$ 为 Prüfer 环，$V$ 为包含 $A$ 的一个赋值环，记其中心为 $\mathfrak p=\mathfrak m_V\cap A$。$A_{\mathfrak p}\subseteq V$，并且 $A_{\mathfrak p}$ 自身是赋值环。若 $x\in V\setminus A_{\mathfrak p}$，则 $x^{-1}$ 属于 $A_{\mathfrak p}$ 的极大理想，从而也属于 $\mathfrak m_V$，但 $x\in V$，矛盾。因此 $V=A_{\mathfrak p}$，其维数至多 $\dim A$，与 (a) 合并得等式。

**(c)** 对 $K(X_1,\ldots,X_m)$ 的任一包含 $A[X_1,\ldots,X_m]$ 的赋值环 $W$，令 $V=W\cap K$。其值群 $\Gamma_V$ 嵌入 $\Gamma_W$。$\Gamma_W/\Gamma_V$ 的有理秩至多 $m$：若若干商值在张量 $\mathbf Q$ 后独立，取实现这些值的非零有理函数，则它们在 $K$ 上代数无关，因为任一多项式关系的各非零项有互不相同的赋值，最小者不能抵消。

考察 $\Gamma_W$ 中一条有限凸子群链。相邻子群与 $\Gamma_V$ 的交严格增加的步数至多 $\operatorname{rank}\Gamma_V$；在每个交不增加的步骤，从较大子群中选一个不在较小子群中的值。所选值模 $\Gamma_V$ 有理线性独立：若有整系数关系，取系数非零的最高步骤，较早各项都在其较小子群中，而该步骤的两个子群和 $\Gamma_V$ 的交相同。因凸子群的商无挠，最高项不能落入较小子群。因此这类步骤至多 $m$。由赋值环的素链对应值群的凸子群链，得到 $\dim W\le\dim V+m$，给出上界。

反过来，设 $v$ 是 $K$ 上的赋值，其赋值环包含 $A$。将多项式 $\sum_\alpha c_\alpha X^\alpha$ 的值定义为所有 $(\alpha,v(c_\alpha))$ 的字典序最小值，忽略零系数。乘积的最低项唯一由两个最低项相乘，故可延拓到分式域的赋值。值群为字典积 $\mathbf Z^m\times\Gamma_v$，秩比原秩多 $m$，且所有 $X_i$ 为正值，赋值环包含 $A[X_1,\ldots,X_m]$。对 $v$ 取上确界得到等式。

**(d)** (a)、(c) 给出 $\dim A[X_1,\ldots,X_m]\le s+m$。若 $s\ge1$，存在一个包含 $A$ 的赋值环有长度 $s$ 的素链。用习题 13 的选元法，链可在由 $s-1$ 个分式生成的子环中收缩，仍保持长度 $s$。将分式元组补足为 $m$ 元组（添零），再用习题 10 得多项式环维数至少 $m+s$。若 $s=0$，由 (a) 知 $A$ 是域，所求等式成立。

**(e)** 若 $\dim_{\rm v}A=s$，(d) 取 $m=s$ 即得 $\dim A[X_1,\ldots,X_s]=2s$。若 $\dim_{\rm v}A<s$，(a)、(c) 给出严格小于 $2s$ 的上界。若 $\dim_{\rm v}A>s$，取长度 $s+1$ 的赋值环素链，选 $s$ 个分式保留链，再由习题 10 得多项式环维数至少 $2s+1$，亦不可能。故等价。

当 Noether 整环 $A$ 有限维 $d$ 时，Noether 环上的多项式维数定理给出 $\dim A[X_1,\ldots,X_d]=2d$，故由等价条件 $\dim_{\rm v}A=d$。若 $A$ 的维数无穷，则 (a) 使赋值维数也无穷。

---
