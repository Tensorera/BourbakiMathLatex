## 题面

设 A 是一个诺特局部环，m 为其极大理想，k = A/m。设 P 为 A-模 k 的一个极小投射分解；对 $n \geqslant 0$ ，我们用 $b_{n}$ 表示自由 A-模 $P_{n}$ 的秩。

a) 证明我们有 $b_0 = 1$ ，并且 $b_1 = \dim_k (m/m^2)$ 是 $m$ 的生成元的最小数目。

b) 若 A 是交换的，我们有 $b_{2} \geqslant \frac{1}{2} b_{1}(b_{1} - 1)$ （考虑正合列 $\mathbf{P}_{2} \to m\mathbf{P}_{1} \to m^{2} \to 0$ ）。 c) 假设环 A 是阿廷环（不一定是交换的）。证明不等式 $b_{2} \geqslant \frac{1}{4} b_{1}^{2}$ （设 $\mathbf{M}_{l}$ 为 $\mathbf{P}_{2}$ 的由元素 $x$ （满足 $d_{2}(x) \in m^{l}\mathbf{P}_{1}$ ）组成的子模；证明我们有

$$
\mathbf {P} _ {2} \subset \mathbf {M} _ {l + 1}
$$

并且存在一个正合列 $0 \to \mathbf{M}_l / \mathbf{M}_{l+1} \to \mathfrak{m}^l \mathbf{P}_1 / \mathfrak{m}^{l+1} \mathbf{P}_1 \to \mathfrak{m}^{l+1} / \mathfrak{m}^{l+2} \to 0$ 。由此推出多项式 $p(t) = \sum_{l} (\dim_k (\mathfrak{m}^l / \mathfrak{m}^{l+1})) t^l$ 满足 $(b_2 t^2 - b_1 t + 1)p(t) \geqslant 0$ （当 $0 \leqslant t \leqslant 1$ ）。通过分别考察情形

$b_{1} = 1, b_{1} \geqslant 2$ ，得出结论。

## 解答

a) 极小自由覆盖在模 $\mathfrak m$ 后给出基。$P_0$ 覆盖 $k$，故 $b_0=1$。$P_1$ 覆盖 $\mathfrak m$，故 $b_1=\dim_k\mathfrak m/\mathfrak m^2$，由 Nakayama 这也是最少生成元数。

b) 记 $K=\ker d_1=d_2(P_2)\subset\mathfrak mP_1$。由 $d_1(\mathfrak m^l P_1)=\mathfrak m^{l+1}$，有
$$
\dim_k(K+\mathfrak m^2P_1)/\mathfrak m^2P_1=b_1^2-\dim_k\mathfrak m^2/\mathfrak m^3.
$$
该商是 $P_2/\mathfrak mP_2$ 的商。交换性使 $\mathfrak m^2/\mathfrak m^3$ 由 $b_1(b_1+1)/2$ 个无序生成元乘积张成，故得不等式。

c) 题中应有 $\mathfrak m^lP_2\subset M_{l+1}$，因为 $d_2(P_2)\subset\mathfrak mP_1$。对每个 $l\ge1$，$d_2$ 给出 $M_l/M_{l+1}$ 到 $\mathfrak m^lP_1/\mathfrak m^{l+1}P_1$ 的单射。若后者某类的 $d_1$ 落入 $\mathfrak m^{l+2}$，可用 $\mathfrak m^{l+1}P_1$ 内的一个元素减去同一 $d_1$ 值，使其进入 $d_2(P_2)$，这证明所给正合性。末箭头满射由上面的等式。

写 $p_i=\dim_k\mathfrak m^i/\mathfrak m^{i+1}$，$h_l=\dim_kM_l/M_{l+1}$。于是 $h_l=b_1p_l-p_{l+1}$，对 $l=0$ 亦为零。所有级数实为多项式，因为根幂零，且
$$
\sum_{j=1}^{l}h_j=\operatorname{length}(P_2/M_{l+1})\le b_2\sum_{i=0}^{l-1}p_i .
$$
对这些部分和按相邻权重差求和，得 $\sum_{l\ge1}h_lt^l\le b_2t p(t)$（$t=1$ 由最后部分和，$0\le t<1$ 由权重 $t^l-t^{l+1}\ge0$）。代入 $h_l$ 的式子并乘 $t$，得 $(1-b_1t+b_2t^2)p(t)\ge0$。若 $b_1\ge2$，取 $t=2/b_1$，且 $p(t)>0$，遂 $b_2\ge b_1^2/4$。若 $b_1=1$，最高非零阶 $p_s>0$ 且 $s\ge1$，则 $h_s=p_s>0$，所以 $b_2\ge1$。$b_1=0$ 时不等式显然。

---
