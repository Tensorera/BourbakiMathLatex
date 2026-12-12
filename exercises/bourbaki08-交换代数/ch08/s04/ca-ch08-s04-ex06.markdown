## 题面

**第 6 题**

令 H 为 Z-型分次环，满足 $H_{n} = \{0\}$ 对 n < 0 成立，且 $H_{0}$ 是 Artin 局部环，H 是有限生成的 $H_{0}$-代数。令 L. 为有限生成自由分次 H-模的有界复形（参见 A, X，第~56页）。于是对每个 i，$L_{i}$ 同构于形如 $\bigoplus_{j=1}^{r_{i}} H(-n_{ij})$ 的 H-模，其中 $n_{ij} \in Z$，而 $H(-k)$ 是满足 $H(-k)_{n} = H_{n-k}$ 的分次 H-模。对于每个有限生成分次 H-模 M，记 $G_{M} \in Q[T]$ 为唯一多项式，使得存在整数 $n_{1} \geqslant 0$ 满足

$$
\mathrm{G} _ {\mathrm{M}} (n) = \sum_ {i <   n} \operatorname{long} _ {\mathrm{H} _ {0}} (\mathrm{M} _ {i}), \quad \text {for} \quad n \geqslant n _ {1}.
$$

证明关系式

$$
\sum_ {i \geqslant 0} (- 1) ^ {i} \mathrm{G} _ {\mathrm{H} _ {i} (\mathrm{L.})} = \sum_ {k \geqslant 0} \frac {(- 1) ^ {k}}{k !} \rho_ {k} \frac {\partial^ {k} \mathrm{G} _ {\mathrm{H}}}{\partial \mathrm{T} ^ {k}}
$$

其中 $\rho_{k} = \sum_{i\geqslant 0}(-1)^{i}\sum_{j = 1}^{r_{i}}n_{ij}$，$n_{ij}$ 是与 $\mathbf{L}_i$ 相关的次数，且 $\mathrm{H}_i(\mathrm{L.})$ 表示复形 $\mathrm{L.}$ 的同调。

## 解答

逐内部次数取长度的 Euler 特征，然后在内部次数 $<n$ 求和（只有有限项），得到
$$
\sum_i(-1)^i\sum_{s<n}\ell(H_i(L)_s)
=\sum_{i,j}(-1)^i\sum_{s<n-n_{ij}}\ell(H_s).
$$
因此，当题中各最终多项式存在时，有
$\sum_i(-1)^iG_{H_i(L)}(T)=\sum_{i,j}(-1)^iG_H(T-n_{ij})$。
对右侧作有限的多项式 Taylor 展开，便得所列导数式，但系数须为
$$
\rho_k=\sum_i(-1)^i\sum_{j=1}^{r_i}n_{ij}^{\,k},
$$
尤其 $\rho_0$ 是交替秩。原文少了幂 $k$：单项复形 $L_0=H(-2)$ 已说明按字面计算错误。

此外题首的任意有限型正分次不足以保证 $G_H$ 存在。取 $H=k[X]$、$\deg X=2$，累计长度是 $\lceil n/2\rceil$，非最终多项式。加上由一次元素生成的假设后，Hilbert–Serre 给这些累计长度的最终多项式，以上完整证明成立。一般带权情形，最初的逐整数 Euler 等式仍成立，且各累计长度可按足够大的共同周期分成最终多项式；移位 $T-n_{ij}$ 须同时移动所取余类。

---
