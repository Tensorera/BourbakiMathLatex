## 题面

¶ 设 $X = (\xi_{ij})$ 是一个 $n$ 阶方阵（在交换域 $K$ 上）；令 $H$ 是 $[1, n]$ 的具有 $p$ 个元素的一个子集，而 $H'$ 为 $H$ 在 $[1, n]$ 中的补集；假设对每对有序指标 $h \in H$ , $k \in H'$ ，

$$
\sum_ {i} \xi_ {i h} \xi_ {i k} = 0.
$$

证明：对 $[1, n]$ 中具有 p 个元素的所有子集 L, M ，有

$$
\rho_ {\mathbf {M}, \mathbf {M} ^ {\prime}} \det (X _ {\mathrm{L}, \mathrm{H}}) \det (X _ {\mathbf {M} ^ {\prime}, \mathbf {H} ^ {\prime}}) - \rho_ {\mathrm{L}, \mathrm{L} ^ {\prime}} \det (X _ {\mathbf {M}, \mathbf {H}}) \det (X _ {\mathrm{L}, \mathrm{H} ^ {\prime}}) = 0.
$$

（把列 $x_h$ （指标 $h \in \mathbf{H}$ ，在 $X$ 中）看作 $\mathbf{E} = \mathbf{K}^n$ 中的向量，把列 $x_k^*$ （指标 $k \in \mathbf{H}'$ ）看作 $\mathbf{E}^*$ 中的向量，并证明 $(n - p)$ -形式 $x_{\mathbf{H}'}^*$ 与 $\phi_p(x_{\mathbf{H}})$ 成比例。）

## 解答

第二项的 $\det X_{L,H'}$ 应为 $\det X_{L',H'}$，否则一般不是方阵。如果两列族中有一个相关，修正后的两项都为零。否则 $H$ 列生成 $p$ 维子空间 $U$。$H'$ 列视为协向量，按正交条件构成 $U^\circ$ 的一组基。于是其顶次楔积与 $\phi_p(\bigwedge_{h\in H}x_h)$ 都是 $\bigwedge^{n-p}U^\circ$ 的非零元素，故成比例。

展开楔积得到 $L$ 坐标 $\det X_{L,H}$；取补后的 $L'$ 坐标是 $\rho_{L,L'}\det X_{L,H}$ 乘一个与 $L$ 无关的符号。另一楔积的 $L'$ 坐标则是 $\det X_{L',H'}$。分别比较 $L'$、$M'$ 两个坐标，交叉相乘并用两个 $\rho$ 的平方都为 $1$，即得修正后的式子。

---
