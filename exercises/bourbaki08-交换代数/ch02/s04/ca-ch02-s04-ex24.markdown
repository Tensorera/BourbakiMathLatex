## 题面

**第 24 题**

**(a)** 设 A 是一个环，M、N 是两个 A-模，其中 M 是有限生成的。证明 $\operatorname{Supp}(\operatorname{Hom}_{\mathbf{A}}(\mathbf{M}, \mathbf{N}))$ 包含于交 $\operatorname{Supp}(\mathbf{M}) \cap \operatorname{Supp}(\mathbf{N})$ 。

**(b)** 给出一个例子，其中 M 与 N 都是有限表示的，而 $\operatorname{Supp}(\operatorname{Hom}_{\mathbf{A}}(\mathbf{M},\mathbf{N}))$ 真包含于 $\operatorname{Supp}(\mathbf{M}) \cap \operatorname{Supp}(\mathbf{N})$ （取 $\mathbf{A} = \mathbf{Z}_{(p)}$ ，$\mathbf{N} = \mathbf{A}$ ）。

**(c)** 设 M 是诸 $Z/p^{k}Z$ （p 素，$k \in N$ ）的直和组成的 Z-模。证明 $\text{Supp}(\text{Hom}_{\mathbf{Z}}(\text{M}, \text{M}))$ 不包含于 $\text{Supp}(\text{M})$ 。

## 解答

**(a)** 若 $M_\mathfrak p=0$，由 $M$ 有限生成，可找同一个 $s\notin\mathfrak p$ 湮灭它的所有生成元，故也湮灭所有 $M\to N$ 的同态。若 $N_\mathfrak p=0$，对每个给定同态 $u$，其像有限生成，故同样可找一个依赖于 $u$ 的 $s\notin\mathfrak p$ 湮灭其像，即 $su=0$。两种情形都使 Hom 在 $\mathfrak p$ 处为零，得到包含。

**(b)** 取 $A=\mathbb Z_{(p)}$、$N=A$、$M=A/(p)$，都是有限表示的。$M$ 是非零挠模而 $A$ 无挠，故 Hom 为零，但 $(p)$ 同时属于二者的支撑。

**(c)** $M=\bigoplus_{k\ge1}\mathbb Z/p^k$ 是挠模，故 $(0)$ 不属于其支撑。可是 $\operatorname{id}_M$ 不被任何非零整数湮灭，因为 $\operatorname{Ann}M=\bigcap_k(p^k)=0$。因此它在 Hom 的 $(0)$ 处局部化中仍非零，给出所需反例。

---
