## 题面

**第 37 题** ¶

设 G 是紧实李群，G' 是有限维连通实李群。假设 L(G) 是单纯的。设 $\rho: G \to G'$ 是抽象群同态。假设 G 中存在 $e_{\alpha}$ 的邻域 V，使得 $\rho(V)$ 相对紧。则 $\rho$ 连续。（设 V' 是 G' 中 $e_{\alpha'}$ 的邻域。设 V'\,' $\subset$ V' 是 $e_{\alpha'}$ 的邻域，使得

$$
(x \in \mathrm{V} ^ {\prime \prime}, x _ {j} \in \rho (\mathrm{V}), y _ {j} \in \rho (\mathrm{V}) \text {   for   } 1 \leqslant j \leqslant n) \Rightarrow \left(\prod_ {i = 1} ^ {n} x _ {i} (y _ {i}, x) x _ {i} ^ {- 1} \in \mathrm{V} ^ {\prime}\right)
$$

其中 $n = \dim G$。可假设 $\rho$ 非平凡。由练习 25，$\operatorname{Ker} \rho$ 是有限的。因此 $\rho(G)$ 不可数，因而不是离散的。于是存在 $g \in G$，其中心化子不开放，且 $\rho(g) \in V''$。使用 §4 练习 9 及其记号，有 $\rho(M(g, n, V)) \subset V'$，且 $M(g, n, V)$ 是 G 中 $e_G$ 的邻域。）

## 解答

只需证 $\rho$ 在 $G^\circ$ 连续，因为单位分支开放，而其他分支可平移。若限制平凡，已成立；否则由第 25 题其核包含于中心。连通紧李群的中心在 Lie 代数单纯时离散从而有限，故 $\rho(G^\circ)$ 不可数。有限维李群中的离散子群至多可数，所以单位在 $\rho(G^\circ)$ 中不是孤立点。$\rho(Z(G^\circ))$ 有限，因此任一单位邻域都有 $\rho(g)$ 在其中，且可取 $g$ 不在 $Z(G^\circ)$。在连通群中，这等价于中心化子不开。

现设 $G$ 连通，并把 $V$ 缩成对称的单位邻域。给定 $G'$ 中的单位邻域 $W$，由 $K=\overline{\rho(V)}$ 紧和交换子乘积的连续性，有更小的单位邻域 $W_0$，使对 $z\in W_0$ 及 $a_i,b_i\in K$，总有
$$
\prod_{i=1}^{\dim G}a_i(b_i,z)a_i^{-1}\in W .
$$
这是因为在 $z=1$ 时全部值为单位，并可对同一紧参数集取统一邻域。选上述 $g$ 使 $\rho(g)\in W_0$。由 §4 练习 9，$M(g,\dim G,V)$ 包含单位邻域，而其像由该公式包含于 $W$。故 $\rho$ 在单位连续，进而处处连续。

---
