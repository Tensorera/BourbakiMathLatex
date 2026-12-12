## 题面

**第 3 题**

继续使用上一习题的记号。设 M 为一个 A-模，带有滤过 $(\mathbf{K}_i)_{i\in\mathbf{Z}}$，使得 $\mathbf{K}_i = \mathbf{M}$ 对 $i \leqslant 0$ 成立。

**a)** 证明分次 A-模 $\mathcal{M} = \sum_{i\in \mathbf{Z}}\mathrm{K}_{i}v^{-i}$ 具有自然的 $\mathcal{A}$-分次模结构。

**b)** 证明分次 A-代数 $\mathcal{A}$ 由其次数为 1 和 -1 的元素生成，当且仅当 A 存在理想 q 使得 $\mathcal{F}_i = \mathfrak{q}^i$（$i \in \mathbf{Z}$）。

**c)** 假设最后一个条件成立，证明滤过 $(\mathbf{K}_i)_{i\in \mathbb{Z}}$ 是 q-良好的，当且仅当 $\mathcal{A}$-分次模 $\mathcal{M}$ 是有限型的。

**d)** 证明若滤过 $(\mathbf{K}_{i})_{i\in\mathbf{Z}}$ 是 q-良好的，则 A-模 M 是 v-无挠的；反之，给定一个无 v-挠的有限生成 A-模 M，可以在其上赋予一个 q-良好滤过，使得伴随 A-模为 M。

## 解答

**a)** $\mathcal F_i K_j\subseteq K_{i+j}$，故 Laurent 模中的乘法限制为 $\mathcal A$ 对 $\mathcal M$ 的作用。规定 $v^{-i}$ 的次数为 $i$，该作用即分次。

**b)** 负一次齐次分量为 $Av$，正一次分量为 $v^{-1}\mathcal F_1$。若它们生成，任何 $n>0$ 的单项乘积必须至少用 $n$ 个正一次因子，因此其系数属于 $\mathcal F_1^n$；反过来，$n$ 个正一次因子的积给这一理想的全部。故取 $\mathfrak q=\mathcal F_1$ 即必要。若滤链为 $\mathfrak q^i$，各正次及负次恰由这些因子生成，得充分性。

**c)** 若过滤良好，$K_{i+1}=\mathfrak q K_i$ 在 $i$ 充分大时成立，各项有限生成（用良好过滤的有限生成模条件），而低次从 $K_i=M$ 以 $v$ 反复生成。故有限个度数内选有限个生成元即可。反之，取齐次有限生成组，度数为 $d_j$，对应元为 $x_j\in M$。则
$$
K_i=\sum_j\mathfrak q^{\,i-d_j}x_j
$$
（指数非正取 $A$），这给有限生成与稳定递推。

**d)** 这里的无挠模指分次 $\mathcal A$-模 $\mathcal M$，不是作为 $A$-模的 $M$。它嵌入 $M[v,v^{-1}]$，故乘 $v$ 单射。反之，设 $N$ 是有限生成分次 $\mathcal A$-模且乘 $v$ 单射。它嵌入 $N[v^{-1}]$，后者由 $v$ 的单位作用识别为 $M[v,v^{-1}]$，其中 $M=N[v^{-1}]_0$。令 $K_i$ 为 $N_i$ 乘 $v^i$ 在这个零次分量中的像。于是 $K_{i+1}\subseteq K_i$，且 $\mathfrak q K_i\subseteq K_{i+1}$，而由齐次有限生成组又得 c) 的公式，故该过滤良好且 $K_i=M$ 于 $i$ 充分小时成立。按构造其 Rees 模正为 $N$。若要求起始条件严格为每个 $i\le0$ 都有 $K_i=M$，可整体平移次数；一般分次 $N$ 只能在相应的平移后满足此额外规范。

---
