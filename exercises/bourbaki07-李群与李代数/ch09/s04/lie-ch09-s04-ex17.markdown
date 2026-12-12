## 题面

**第 17 题** ¶

我们沿用上一习题的记号；再假定子群 H 是净的（习题 15）。

**a)** 证明 $\mathrm{R}(\mathrm{G},\mathrm{T})$ 包含于 $\mathrm{X}(\mathrm{T})$ 中由诸 $\mathrm{R}(\lambda)$（$\lambda\in B_{H}$）的并所生成的子群。

**b)** 设 $\Delta$ 是 S 中由诸 $s \in S$（满足 $\lambda(s) = \mu(s)$，对所有 $\lambda, \mu$ 属于 $B_{H}$）组成的子群的单位元连通分支。证明存在 R(G,T) 的一个基 $\{\alpha_{1}, \ldots, \alpha_{l}\}$ 和一个整数 k，$0 \leq k \leq l - 1$，使 $\Delta$ 是满足下列条件的 $t \in T$ 组成的集合的单位元连通分支

$$
\alpha_ {1} (t) = \dots = \alpha_ {k} (t) = 1, \alpha_ {k + 1} (t) = \dots = \alpha_ {l} (t).
$$

（设 $x$ 是 $\mathrm{L}(\mathrm{S})$ 中使 $\delta(\lambda)(x) = 2\pi i$（对所有 $\lambda \in \mathrm{B}_{\mathrm{H}}$）成立的元素；由 $a$) 推出 $\exp x \in \mathrm{C}(\mathrm{G})$。选取 $\{\alpha_1, \ldots, \alpha_l\}$，使 $i\delta(\alpha_j)(x)$ 为零（对 $1 \leq j \leq k$）且 $< 0$（对 $k + 1 \leq j \leq l$）；然后证明对所有 $\lambda \in \mathrm{B}_{\mathrm{H}}$，$\mathrm{R}(\lambda)$ 中的每个根都可写成

$$
\alpha_ {j} + n _ {1} \alpha_ {1} + \dots + n _ {k} \alpha_ {k},
$$

其中 $j \geq k + 1$ 且 $n_i \in \mathbf{N}$。利用 $a)$ 得出结论。

**c)** 证明整数 k 不依赖于环面 S、T 或基 $B_{H}, \{\alpha_{1}, \ldots, \alpha_{l}\}$ 的选取；它等于 $Z_{\mathrm{G}}(\Delta)$ 的换位子群的秩。

## 解答

**a)** 置 $M=\sum_{\lambda\in B_H}\mathbb ZR(\lambda)$。取 $A=\bigcap_{\chi\in M}\ker\chi\subset T$。由习题 16 e)，每个 $H$ 根空间的所有 $G$ 根分量均在 $Z_G(A)$ 的复李代数中。$S$ 也在其中，故 $H\subset Z_G(A)_0$。后者含 $T$；净性给出 $Z_G(A)_0=G$。于是所有根在 $A$ 上平凡，即属于 $M$。

**b)** 先设 $G$ 非交换，因此净的 $H$ 非交换且 $B_H$ 非空。取 $x$ 如题，并写 $q(\alpha)=d\alpha(x)/(2\pi i)$。由 a)，因生成根的取值均为 $1$，所有 $q(\alpha)$ 都是整数。选取简单根使 $x$ 在闭正室中，并排序使 $q(\alpha_j)=0$ 恰在 $j\le k$。对 $\beta\in R(\lambda)$、$\lambda\in B_H$，有 $q(\beta)=1$，故 $\beta$ 为正根。展开 $\beta$ 时只能有一个取值非零的简单根，其系数为 $1$、其自身的取值也为 $1$。因此
$$
\beta=\alpha_j+\sum_{i\le k}n_i\alpha_i,\qquad j>k,\quad n_i\in\mathbb N.
$$
再由 a)，这些根的整组合包含所有简单根，故 $j>k$ 的每个指标都实际出现，亦即 $q(\alpha_j)=1$ 对所有 $j>k$ 成立。

这组方程在 $T$ 中给出的单位元分支的李代数为 $\mathbb R x+\operatorname{Lie} C(G)$。同样，$\Delta$ 的李代数为 $\mathbb R x+\operatorname{Lie} C(H)$。因 $C(H)=C(G)\cap H$，所以按原题一般的连通紧群假设，应在等式右边取 $S$ 中的解，或者把左边写成 $\Delta C(G)_0$。若 $G$ 半单，两个中心的李代数都为零，原式成立。举例说，$G=\mathrm{SU}(2)\times\mathbb U(1)$、$H=\mathrm{SU}(2)\times\{1\}$ 时 $H$ 净，$\Delta=S$，而题列只有一个根且 $k=0$，故右边是整个 $T$，多出一个中央圆。在交换群的无根情形，题列 $0\le k\le l-1$ 无解，可直接取 $\Delta=S$，并以下文中央化子公式定义 $k=0$。

**c)** $C(H)_0$ 是中央的，所以根在 $\Delta$ 上平凡恰等价于在 $x$ 上导数为零。这些根组成由 $\alpha_1,\ldots,\alpha_k$ 生成的子系。环面中央化子 $Z_G(\Delta)$ 连通，其导群秩便是 $k$。改变 $B_H$ 由 $H$ 的 Weyl 群共轭 $\Delta$，改变 $S$ 由 $H$ 共轭；改变陪衬极大环面 $T$ 不改变 $Z_G(\Delta)$。因此 $k$ 独立于全部选择。

---
