## 题面

设 K 是一个代数闭交换域（域），V 是 K 上一个有限维向量空间，G 是 $\operatorname{Aut}(V)$ 的一个子幺半群，使得 K[G]-模 V 是单模。证明若标量 $\operatorname{Tr}(g)$（$g \in G$）组成的集合有限，则 G 有限（由伯恩赛德定理推出 G 含一个基 $(g_{i})_{i \in I}$（$\operatorname{End}(V)$ 的），并考虑映射 $g \mapsto (\operatorname{Tr}(gg_{i}))$（从 G 到 $K^{I}$））。

## 解答

$G$ 的 $K$-线性包是一个子代数，因为 $G$ 是子幺半群。由其在 $V$ 上的作用不可约，Burnside 定理说明该包等于 $\operatorname{End}_K(V)$。因而可从 $G$ 中选出一组有限基 $(g_i)_{i\in I}$。映射
$$
g\longmapsto \bigl(\operatorname{Tr}(gg_i)\bigr)_{i\in I}
$$
是单射，因为迹配对 $(a,b)\mapsto\operatorname{Tr}(ab)$ 非退化（在矩阵单位基上直接可见）。每个 $gg_i$ 都在 $G$ 中，所以各坐标值来自题设的有限集合。有限多个这样的坐标只能给出有限种值，故 $G$ 有限。

---
