## 题面

**第 27 题** ¶

设 A 为环，B 为交换 A-代数且是 Zariski 环，N 为有限生成 B-模。

**(a)** 假设 B 的理想 $\mathfrak{I}$ 包含于 B 的 Jacobson 根，且对 $\mathbf{N} / \mathfrak{I}^{n + 1}\mathbf{N}$，A-模 $n\geqslant 0$ 都是平坦的。证明 N 是平坦 A-模。（若 $v\colon \mathbf{M}\to \mathbf{M}'$ 是有限生成 A-模的单射同态，则必须证明 $u = v\otimes 1:\mathbf{M}\otimes_{\mathbf{A}}\mathbf{N}\rightarrow \mathbf{M}'\otimes_{\mathbf{A}}\mathbf{N}$ 是单射。将其化约到证明如下命题：若记 $\mathbf{N}_n = \mathbf{N} / \mathfrak{I}^{n + 1}\mathbf{N}$ 且 $u_{n} = v\otimes 1_{\mathbf{N}_{n}}$，则同态 $\lim u_n$ 是单射；这里使用 $\mathfrak{I}$ 和 $\mathbf{M}\otimes_{\mathbf{A}}\mathbf{N}$ 上的 $\mathbf{M}'\otimes_{\mathbf{A}}\mathbf{N}$-进拓扑是 Hausdorff 这一事实。）

**(b)** 设 $b$ 为包含于 $\mathbf{B}$ 的 Jacobson 根中的元素，且乘以 $b$ 在 $\mathbf{N}$ 上是单射。证明若 $\mathbf{N} / b\mathbf{N}$ 是平坦 A-模，则 $\mathbf{N}$ 是平坦 A-模（将其化约到 (a) 中的情形）。

**(c)** 进一步假设 A 是极大理想为 m、剩余域为 $k = A/m$ 的局部环，且 mB 包含于 B 的 Jacobson 根。令 P 为平坦 A-模的 B-模，$u: N \to P$ 为满足 $u \otimes 1_k: N \otimes_A k \to P \otimes_A k$ 是单射的同态。证明 N 是平坦 A-模且 u 是单射。（将其化约到证明对于每个有限生成 A-模 M，同态 $u \otimes 1_M: N \otimes_A M \to P \otimes_A M$ 是单射；注意 $N \otimes_A M$ 上的 m-进拓扑是 Hausdorff 的；然后使用第 2 节，第 8 节，定理 1 的推论 1，考察交换图

$$
\begin{array}{c} \operatorname{gr} _ {0} (\mathbf {N}) \otimes_ {k} \operatorname{gr} (\mathbf {M}) \xrightarrow {\operatorname{gr} _ {0} (u) \otimes 1} \operatorname{gr} _ {0} (\mathbf {P}) \otimes_ {k} \operatorname{gr} (\mathbf {M}) \\ \Biggl \downarrow \\ \operatorname{gr} (\mathbf {N} \otimes_ {\mathbf {A}} \mathbf {M}) \xrightarrow [ \operatorname{gr} (u \otimes 1) ]{} \operatorname{gr} (\mathbf {P} \otimes_ {\mathbf {A}} \mathbf {M}) \end{array}
$$

并使用 P 的平坦性，其中竖直箭头是第 2 节习题 6 的典范同态。）

## 解答

---
