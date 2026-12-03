## 题面

仅在习题 1 至 5 中，K 表示一个完备的非阿基米德、非离散的赋值域，其赋值记为 $x \mapsto |x|$ 。我们还用 $\mathrm{G} \subset \mathbf{R}_{+}^{*}$ 表示 $\mathrm{K}^{*}$ 在映射 $x \mapsto |x|$ 下的像。所考虑的巴拿赫空间都是 $\mathrm{K}$ 上的巴拿赫空间。

设 E 是局部凸空间，u 是 E 的一个紧自同态。用 $E_{b}^{\prime}$ 表示赋有有界收敛拓扑的 E 的对偶空间。线性映射 $^{t}u \circ ^{t}u$ 是 $E_{b}^{\prime}$ 的一个紧自同态。

## 解答

选绝对凸零邻域 $U\subset E$，使 $K=\overline{u(U)}$ 紧。$K$ 有界，故 $V=\{\ell\in E'_b:\sup_K|\ell|\le1\}$ 是零邻域。记转置为 $u^{\mathsf t}$。对 $\ell\in V$ 有 $u^{\mathsf t}(\ell)\in U^\circ$，其中 $U^\circ$ 是等度连续的极集，在弱星拓扑下紧。

现在 $u^{\mathsf t}:U^\circ\to E'_b$ 关于该两个拓扑连续。实际上，对任意有界集 $D\subset E$，$u(D)$ 由 $D\subset aU$ 知为相对紧；弱星收敛的等度连续泛函族在 $\overline{u(D)}$ 上一致收敛（取有限邻域网并用等度连续性）。故 $u^{\mathsf t}(U^\circ)$ 在强对偶中紧，且包含 $(u^{\mathsf t})^2(V)$，所以平方紧。

---
