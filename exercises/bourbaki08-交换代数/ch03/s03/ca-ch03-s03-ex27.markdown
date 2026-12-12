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

**(a)** 考虑任意有限生成右 $A$ 模的单射 $M\to M'$。$M\otimes_A N$、$M'\otimes_A N$ 都是有限生成 $B$ 模；因 $\mathfrak I$ 在 Jacobson 根内，$\mathfrak I$-进拓扑分离。相应第 $n$ 级商为与 $N/\mathfrak I^{n+1}N$ 的张量，题设使一级级的诱导映射都单射。因而原张量映射的核落在源的所有 $\mathfrak I$ 幂中，为零。对所有有限生成右理想到 $A$ 的包含应用此结论，由理想平坦判据 $N$ 平坦。

**(b)** $b$ 乘法单射给出 $N/bN\simeq b^iN/b^{i+1}N$，由乘 $b^i$ 实现。故 $N/b^{i+1}N$ 沿有限滤过是平坦模的扩张，依次都平坦。对 $\mathfrak I=(b)$ 应用 (a)。

**(c)** 取有限生成右 $A$ 模 $M$，记进滤过的伴随分次为 $\operatorname{gr}$。从
$$
\operatorname{gr}(M)\otimes_k(N/\mathfrak mN)\longrightarrow
\operatorname{gr}(M\otimes_A N)
$$
得到典范满射，因为张量积的第 $j$ 个进滤过项由 $M\mathfrak m^j$ 与 $N$ 的张量像生成，且在第 $j$ 个分次商中可以模去 $\mathfrak m N$。对 $P$ 的同一映射是同构，因为平坦性识别 $(M\mathfrak m^j)\otimes_A P$ 与张量中的相应子模，并保持分次商；该分次商上 $A$ 的作用经 $k$。现在在两个典范箭头之间用 $u$ 得交换方块。上层箭头由题设模 $\mathfrak m$ 单射及 $k$ 为域而单射；右边典范箭头是同构，左边满射，故底层的 $\operatorname{gr}(1_M\otimes u)$ 单射。$M\otimes_A N$ 是有限生成 $B$ 模，且 $\mathfrak mB$ 在根中，故源进拓扑分离，于是 $1_M\otimes u$ 单射。

任一右模是其有限生成子模的过滤并，张量与过滤直极限交换，且过滤直极限保单射，故对任一 $M$ 都成立。取 $M=A$ 得 $u$ 单射。对任一右模单射，与 $P$ 张量仍单射；与上述到 $P$ 的单射组成交换方块，便知与 $N$ 张量也单射。故 $N$ 平坦。

---
