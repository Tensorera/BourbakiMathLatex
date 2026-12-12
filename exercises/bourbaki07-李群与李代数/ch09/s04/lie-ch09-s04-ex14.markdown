## 题面

**第 14 题**

假定群 G 是概单的；用 h 表示 R(G,T) 的 Coxeter 数（第 VI 章，§1，节 11）。若存在 G 的一个极大环面 S，使 g 属于 $\mathrm{N}_{\mathrm{G}}(\mathrm{S})$，且 g 在 $\mathrm{W}_{\mathrm{G}}(\mathrm{S})$ 中的类是一个 Coxeter 变换（同上），则称 G 的元素 g 为 Coxeter 元。

**a)** 证明任意两个 Coxeter 元都共轭（按节 5 命题 10 的推论的证明方式论证）。

**b)** 每个 Coxeter 元 g 都是正则的，且满足 $g^{h} = z_{G}$，其中 $z_{G}$ 是习题 13 中定义的 C(G) 的元素；特别地，视 $z_{G}$ 等于或不等于 e，g 的阶为 h 或 2h（利用习题 12 f)）。

**c)** 元素 $g \in G$ 是 Coxeter 元，当且仅当 $Ad g \otimes 1_{C}$（$g_{C}$ 的自同构）满足第 VIII 章，§5，习题 5 f) 的诸等价条件。

$d$ ) 证明每个正则元 $g$（属于 $\mathbf{G}$，满足 $g^{h}\in \mathrm{C}(\mathrm{G})$）都是 Coxeter 元；当 $p < h$ 时，不存在正则元 $k$ 满足 $k^p\in \mathrm{C}(\mathrm{G})$。

## 解答

**a)** 先共轭参与定义的极大环面，使之同为 $T$，再用提升的 Weyl 元共轭，使两者在 $W$ 中的像同为 $c$。若一个提升为 $x$，由 $t\in T$ 共轭所得的提升为 $t c(t)^{-1}x$。因 $1-c$ 在 $\mathfrak t$ 上可逆，$t\mapsto t c(t)^{-1}$ 是满射，故同一 $c$ 的提升皆共轭。

**b)** 将 $g$ 提升到单连通覆盖群。在对应的 Weyl 群中，它仍提升 Coxeter 元。习题 12 f) 及其证明中的提升无关性给出其 $h$ 次幂等于覆盖群的 $z$；习题 13 b) 将等式传至 $G$。Ad $g$ 在 $\mathfrak t_{\mathbb C}$ 上无不动向量。它循环置换根空间，每个根轨道长度 $h$（第 VI 章 §1 命题 33）；又 $(\operatorname{Ad}g)^h=1$，故每个这样的循环给出恰好一维不动空间。根数是 $h\operatorname{rk}G$，所以不动空间维数恰为 $\operatorname{rk}G$，即 $g$ 正则。因 $g$ 的 Weyl 像阶为 $h$，$g^h=z_G$ 精确给出题列两个可能的阶。

**d)** 可在单连通覆盖群中检验论断。覆盖保持李代数中央化子，且中心的原像是中心，因为与某个固定提升的交换子在离散的覆盖核内连续变化。采用 $\exp(2\pi i x)$ 的归一化：任意一个正则共轭类可由基本仿射室内部的 $x$ 表示，即
$$
\alpha_i(x)>0\quad(1\le i\le l),\qquad
\theta(x)=\sum_i n_i\alpha_i(x)<1,
$$
其中 $\theta$ 为最高根，$\sum_i n_i=h-1$。若 $g^p$ 在中心，则 $p\alpha_i(x)$ 均为正整数，从而
$$
h-1\le\sum_i n_i\,p\alpha_i(x)=p\theta(x)<p.
$$
这给出 $p\ge h$。若 $p=h$，不等式迫使所有整数 $p\alpha_i(x)$ 都等于 $1$，所以只有同一个室内代表。由 b) 已有 Coxeter 元满足条件，故它们正是这一正则共轭类。再下降到 $G$ 即得结论。

**c)** 第 VIII 章 §5 习题 5 f) 的等价条件之一是：自同构正则，且其阶为 $h$。内自同构 $\operatorname{Ad}g\otimes1$ 正则恰表示 $g$ 的李代数中央化子维数为 $\operatorname{rk}G$；它的阶是使 $g^p$ 属于中心的最小正整数 $p$。由 b)、d)，这两个要求合在一起恰刻画 Coxeter 元。

---
