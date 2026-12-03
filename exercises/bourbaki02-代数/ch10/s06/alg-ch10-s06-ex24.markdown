## 题面

设 K 是一个交换域，L 是 K 的有限伽罗瓦扩张，其伽罗瓦群为 G。

设 V（相应地 V'）是一个 K-向量空间，t（相应地 t'）是 V（相应地 V'）上的一个 (p, q) 型张量（III，p.～63）。(V, t) 到 (V', t') 的一个 K-同构（或简称同构）是一个 K-线性同构 u : V → V'，使得 (T^p(u) ⊗ T^q(ü))(t) = t'。我们用 V\_L 表示 L-向量空间 L ⊗\_K V，并用 t\_L 表示 V\_L 上由 t 经标量扩张得到的 (p, q) 型张量。我们用 F\_{L/K}(V, t) 表示由满足 (W\_L, τ\_L) L-同构于 (V\_L, t\_L) 的偶 (W, τ) 的同构类所构成的集合。

a) 设 M 为 $(V_{L}, t_{L})$ 的 L-自同构群。对于 $m \in M$ 和 $\sigma \in G$ ，我们设

$$
{ } ^ { \sigma } m = \pi _ { \mathrm{v} } ( \sigma ) \circ m \circ \pi _ { \mathrm{v} } ( \sigma ) ^ { - 1 } ,
$$

其中 $\pi_{\mathbf{V}}: \mathbf{G} \to \operatorname{Aut}_{\mathbf{K}}(\mathbf{V}_{\mathbf{L}})$ 表示 $\mathbf{G}$ 在 $\mathbf{V}_{\mathbf{L}} = \mathbf{L} \otimes_{\mathbf{K}} \mathbf{V}$ 上的、由 $\mathbf{G}$ 在 $\mathbf{L}$ 上的作用导出的作用。证明这样就定义了 $\mathbf{G}$ -群结构于 $\mathbf{M}$ 上。

b) 设 (W, τ) 是 $F_{L/K}(V, t)$ 的一个元素，并设 u 是从 $(\mathrm{V}_{\mathrm{L}}, t_{\mathrm{L}})$ 到 $(\mathrm{W}_{\mathrm{L}}, \tau_{\mathrm{L}})$ 上的一个 L-同构。对于 $\sigma \in G$ ，我们用 $f_{u}(\sigma)$ 表示 M 的元素 $u^{-1} \circ \pi_{\mathbf{W}}(\sigma) \circ u \circ \pi_{\mathbf{V}}(\sigma)^{-1}$ 。证明 $f_{u} \in Z^{1}(\mathbf{G}, \mathbf{M})$ （习题 23），并且它在 $H^{1}(\mathbf{G}, \mathbf{M})$ 中的类不依赖于 u 的选择；把它记为 $\theta(\mathbf{W}, \tau)$ 。

c) 证明映射 $\theta : F_{L/K}(V, t) \to H^1(G, M)$ 是双射的，并且有 $\theta(V, t) = e_M$ .

## 解答

写 $\pi(\sigma)=\pi_V(\sigma)$。

**(a)** $\pi(\sigma)$ 是 $\sigma$-半线性且固定由 $K$ 延拓的张量 $t_L$，因此 $\pi(\sigma)m\pi(\sigma)^{-1}$ 为 $L$-线性且仍保持 $t_L$。$\pi(\sigma\tau)=\pi(\sigma)\pi(\tau)$ 给出群作用。

**(b)** 令 $S_\sigma=u^{-1}\pi_W(\sigma)u$。它是 $\sigma$-半线性的，且 $(S_\sigma)_\sigma$ 为群作用，并保持 $t_L$。因 $S_\sigma=f_u(\sigma)\pi(\sigma)$，相乘给
$$
f_u(\sigma\tau)=f_u(\sigma)\,{}^\sigma f_u(\tau).
$$
另一同构写成 $um$，其中 $m\in M$；相应交叉同态为 $m^{-1}f_u(\sigma)\,{}^\sigma m$，所以给出相同的类。若换为同构的 $K$-对 $(W',\tau')$，以其 $K$-同构复合 $u$，因它与半线性作用交换而公式相同。

**(c)** 给定交叉同态 $f$，在 $V_L$ 上定义新的半线性作用 $S_\sigma=f(\sigma)\pi(\sigma)$，它仍固定 $t_L$。设 $W=V_L^S$。半线性 Galois 下降给出自然的 $L\otimes_K W\simeq V_L$，且固定张量唯一来自 $W$ 上的张量 $\tau$。为见向量空间的下降，取 $L/K$ 的迹对偶基 $b_i,c_i$，有 $\sum_i b_i\sigma(c_i)=\delta_{\sigma,1}$（由迹对偶及自同构线性独立性）。于是任意 $v$ 可写成
$$
v=\sum_i b_i\sum_\sigma S_\sigma(c_i v),
$$
内和是固定向量。反之若 $K$-线性独立的固定向量存在 $L$-线性关系，取最短关系并归一化首系数，再对其施半线性作用并相减，最短性使各系数固定，矛盾。这证明下降同构。由张量与对偶对这有限标量扩张的自然识别，固定张量确实下降。

等价的 $f$ 给出由 $m\in M$ 共轭的两个半线性作用，故它们的固定空间及张量在 $K$ 上同构。反之，固定空间的张量同构扩张后交织两个半线性作用，得到等价交叉同态。这个过程与 (b) 互逆。取 $u=1$ 可见 $\theta(V,t)=e_M$。

---
