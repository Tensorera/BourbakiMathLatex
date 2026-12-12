## 题面

设 $\mathbf{m}$ 是 $\mathbf{T}$ 上取值于 $\mathbf{F}$ 的向量测度，是 $q$-可优超的（对一个下半连续半范数 $q$，在 $\mathbf{F}$ 上）。试证：对每个函数 $f \geqslant 0$（属于 $\mathcal{H}(\mathbf{T})$），

$$
\int f d (q \circ \mathbf {m}) = \sup \sum_ {i} q (\mathbf {m} (f _ {i})),
$$

其中 $(f_i)$ 取遍 $\mathcal{H}(\mathrm{T})$ 中元素的所有满足 $\sum_{i}|f_i| \leqslant f$ 的有限序列。（按第 II 章 §2，第 2 号定理 1 的方式论证。）

## 解答

记 $\nu=q(m)=\sup_{z'\in P}|z'\circ m|$，$P$ 为 $q$ 的极集。一向由 $q(m(f_i))\le\int|f_i|d\nu$ 及 $\sum_i|f_i|\le f$ 得到。

反向用正测度格的 Riesz–Kantorovich 公式：
$$
\nu(f)=\sup\left\{\sum_j |z'_j\circ m|(h_j): z'_j\in P,\ h_j\in\mathcal K(T)_+,\ \sum_jh_j=f\right\}.
$$
这由有限确界的分解公式再对有限子族取上确界得到。对固定分解，变差公式允许取 $g_j\in\mathcal K(T)$、$|g_j|\le h_j$，使 $(z'_j\circ m)(g_j)$ 任意接近 $|z'_j\circ m|(h_j)$。于是 $\sum_j|g_j|\le f$，且 $\sum_jq(m(g_j))\ge\sum_j(z'_j\circ m)(g_j)$，取上确界即得结论。

---
