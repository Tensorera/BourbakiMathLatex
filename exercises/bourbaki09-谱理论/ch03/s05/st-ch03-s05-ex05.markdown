## 题面

在下面的习题中，当 E 是巴拿赫空间时，我们用 $\mathcal{C}alk(E)$ 表示卡尔金代数 $\mathcal{L}(E)/\mathcal{L}^{c}(E)$ 。用 $\pi$ 表示从 $\mathcal{L}(E)$ 到 $\mathcal{C}alk(E)$ 上的典范投影 。

若 E 是复希尔伯特空间，我们给 $\mathcal{C}alk(\mathrm{E})$ 赋以由 $\mathcal{L}(\mathrm{E})$ 的对合经取商而诱导的对合。

设 E 是复希尔伯特空间。

**a)** 设 $n$ 是满足 $n \geqslant 2$ 的整数。我们置 $\mathrm{I} = \mathbf{N} \times \{0, \ldots, n\}$ 。设 $(\sigma_i)_{1 \leqslant i \leqslant n}$ 是 I 的由下式定义的置换族

$$
\begin{array}{c} \sigma_ {i} (m, i) = (m - 1, i) \text {for} m \geqslant 1 \\ \sigma_ {i} (0, i) = (0, i - 1) \\ \sigma_ {i} (m, i - 1) = (m + 1, i - 1) \text {for} m \geqslant 0 \\ \sigma_ {i} (m, j) = (m, j) \text {for} m \geqslant 0 \text {and} j \notin \{i, i - 1 \}. \end{array}
$$

**b)** 用 $(e_{m,i})$ 表示 $\ell^{2}(\mathrm{I})$ 的典范标准正交基。设 $u_{i}$ 是 $\ell^{2}(\mathrm{I})$ 的自同态，使得 $u_{i}(e_{m,j}) = e_{\sigma_{i}(m,j)}$ 对所有 $(m,j) \in \mathrm{I}$ 成立。自同态 $u_{i}$ 是酉的。

**c)** 元素 $\pi(u_i)$ 两两交换。

$d)$ 不存在 E 的由两两交换的酉自同态组成的族 $(v_{1},\ldots,v_{n})$ ，使得 $\pi(v_{i})=\pi(u_{i})$ 对所有 $i$ 成立。

## 解答

**(a, b)** 对第 $i$ 列，每个 $(m,i)$ 的唯一原像为 $(m+1,i)$。对第 $i-1$ 列，$(0,i-1)$ 的原像为 $(0,i)$，而 $m\ge1$ 时 $(m,i-1)$ 的原像为 $(m-1,i-1)$。其余列原样不动。这给出 $\sigma_i$ 的双射性，因此 $u_i$ 是置换标准正交基的酉算子。

**(c)** 模掉有限秩时，$u_i$ 等于在第 $i-1$ 列取单边移位 $S$、在第 $i$ 列取 $S^*$、其他列取恒等的对角块算子。不同 $i$ 的这些块在 Calkin 代数中交换，因为 $\pi(S)$ 酉，和 $\pi(S^*)$ 互逆。

**(d)** 只需考虑相邻的 $u_1,u_2$。在第 $0,1,2$ 列的 Calkin 分量中，它们依次为 $(w,1),(w^*,w),(1,w^*)$，其中 $w=\pi(S)$ 是酉元，其余列为 $(1,1)$。在二维环面内考虑三条圆
$$
\{(z,1)\},\qquad\{(\bar z,z)\},\qquad\{(1,\bar z)\}\qquad(|z|=1).
$$
它们仅在 $(1,1)$ 相交。在第一条圆定义一个函数为 $z$，在另外两条定义为 $1$，于交点一致，故是并集上的连续函数。用 Tietze 延拓定理（分别延拓实部和虚部）为整个环面上的连续函数 $F$。

若有可交换的酉提升 $v_1,v_2$，联合连续谱演算给出正规算子 $F(v_1,v_2)$。取商后谱演算逐列应用，按 $F$ 的选取，等于由 $S$ 在第 $0$ 列、恒等在其余列的直和所给出的商元素。这个直和 Fredholm，指标绝对值为一。因此 $F(v_1,v_2)$ 亦 Fredholm 且同指标。但正规 Fredholm 算子的核与余核等维，指标为零（§3 第 6 题），矛盾。

---
