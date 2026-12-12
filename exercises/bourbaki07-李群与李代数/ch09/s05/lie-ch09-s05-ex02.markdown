## 题面

**第 2 题**

**a)** 设 E 是一个单连通拓扑空间，$u : E \to G$ 是满足 $u(E) \subset G_r$ 的连续映射。证明 u（《一般拓扑学》第 XI 章）同伦于以 e 为值的常值映射（考察覆盖 $\varphi_r : (G/T) \times t_r \to G_r$；把 u 提升为 $\tilde{u} : E \to (G/T) \times t$，再利用 t 可缩这一事实）。

$^{*}b)$ 证明群 $\pi_{2}(G)$ 为零。

（设 $u: \mathbf{S}_2 \to \mathbf{G}$ 是一个 $\mathrm{C}^\infty$ 类映射；利用命题 1 与横截性定理，证明 $u$ 同伦于一个像包含于 $\mathrm{G}_r$ 中的映射，然后应用 $a).)_*$

## 解答

**a)** 由覆盖提升定理，将 $u$ 提升为 $(a,x):E\to (G/T)\times\mathfrak t_r$。令 $\varphi:G/T\times\mathfrak t\to G$ 为 $\varphi(gT,X)=g\exp(X)g^{-1}$。由于 $T$ 中元素与 $\exp X$ 交换，映射定义良好。从 $u$ 到常值 $e$ 的同伦为
$$
(y,t)\longmapsto\varphi\bigl(a(y),(1-t)x(y)\bigr),
\quad 0\le t\le1 .
$$

**b)** 对每个根 $\alpha$，记 $H_\alpha$ 为 $T$ 与根子群 $S_\alpha$ 生成的紧子群，其维数为 $\operatorname{rk}G+2$。它逐点中央化 $\ker(\alpha:T\to\mathbb U(1))$，故定义光滑映射
$$
(G/H_\alpha)\times\ker\alpha\longrightarrow G,\qquad (gH_\alpha,k)\longmapsto gkg^{-1}.
$$
源的维数为 $\dim G-3$（允许 $\ker\alpha$ 有有限个分支）。这些有限个映射的像覆盖全部非正则元素，因为每个元素共轭到 $T$，而在 $T$ 中非正则恰有某一根取值 $1$。将任意球面映射光滑化；由带参数横截性（参数取在 $G$ 中左平移）可任意小地平移，使它与这些映射同时横截。源维数与 $2$ 的和小于 $\dim G$，故所有交点都消失。小平移给出同伦，于是可用 a) 消去球面映射。在以群单位元为基点时，也可沿同伦逐时乘以基点像的逆来固定基点。故 $\pi_2(G)=0$。

---
