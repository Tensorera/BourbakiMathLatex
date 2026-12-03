## 题面

设 G 是一个阶为 n 的有限群，M 是一个 $\mathbf{Z}^{(G)}$ -模。证明对每个 $q \geqslant 1$ ，Z-模 $\mathrm{H}^{q}(\mathrm{G}, \mathrm{M})$ 和 $\mathrm{H}_{q}(\mathrm{G}, \mathrm{M})$ 都被 n 零化（考虑 C(G, M) 到自身的同伦 h，其定义为

$$
h f (g _ {1}, \dots , g _ {q}) = (- 1) ^ {q} \sum_ {g \in G} f (g _ {1}, \dots , g _ {q}, g)
$$

当 $f \in \mathbf{C}^{q+1}(\mathbf{G}, \mathbf{M})$ 和 $g, g_1, \ldots, g_q \in \mathbf{G}$ ）。若 $\mathbf{M}$ 是一个平坦的有限生成 $\mathbf{Z}$ -模，则群 $\mathrm{H}^q(\mathbf{G}, \mathbf{M})$ 和 $\mathrm{H}_q(\mathbf{G}, \mathbf{M})$ 对 $q \geqslant 1$ 是有限的。

## 解答

在齐次标准分解 $E_q=\mathbb Z[G^{q+1}]$ 上，微分为各顶点删除的交替和。定义
$$
s_q(g_0,\ldots,g_q)=(-1)^{q+1}\sum_{g\in G}(g_0,\ldots,g_q,g).
$$
它是 $G$-等变的，因为同时平移所有顶点只置换求和下标。对 $q\ge1$，删去新末顶点给出 $n$ 倍原链；删去任何先前顶点的项在 $ds+sd$ 中符号相反。因此 $ds+sd=n\,1$ 在正次数成立。将其与 $M$ 张量（对平凡右模的分解可用 $g\mapsto g^{-1}$ 转换），即得同调乘以 $n$ 为零。对 $\operatorname{Hom}_{\mathbb Z[G]}(E,M)$，预合成同一 $s$ 给出上同调乘以 $n$ 为零；转到非齐次坐标，末位齐次顶点遍历 $G$ 恰等价于末参数遍历 $G$，得到题中的公式。

若 $M$ 是有限生成阿贝尔群，则每个张量群和 Hom 群都是有限多个 $M$ 的直和或积，故有限生成。同调是有限生成阿贝尔群的子商，正次数又被 $n$ 杀掉，故有限。这里不需要额外的平坦性。

---
