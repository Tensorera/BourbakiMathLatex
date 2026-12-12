## 题面

**第 20 题**

设 g 是环 K 上满足 $pK = \{0\}$ 的李代数（p 为素数）。g 到自身的映射 $x \mapsto x^{[p]}$ 称为 p-映射，如果它满足关系式

$$
\begin{array}{r l} & {\operatorname{ad} x ^ {[ p ]} = (\operatorname{ad} x) ^ {p}} \\ & {(\lambda x) ^ {[ p ]} = \lambda^ {p} x ^ {[ p ]}} \\ & {(x + y) ^ {[ p ]} = x ^ {[ p ]} + y ^ {[ p ]} + \Lambda_ {p} (x, y) \quad (\mathrm{cf.Exercise19(b)})} \end{array}
$$

对于 $x, y$（属于 $\mathfrak{g}$）以及 $\lambda \in \mathbf{K}$。李 $p$-代数定义在 $\mathbf{K}$ 上，是赋予其一个 $\mathbf{K}$ 上的李代数结构和一个 $p$-映射所得到的结构。每个 $\mathbf{K}$ 上的结合代数都是李 $p$-代数，其中 $[x, y] = xy - yx$ 且 $x^{[p]} = x^p$（练习 19）。映射 $u$ 将李 $p$-代数 $\mathfrak{g}$ 映入李 $p$-代数 $\mathfrak{g}'$；称为 $p$-同态，只要 $u$ 是李代数同态且 $u(x^{[p]}) = (u(x))^{[p]}$。证明，在李 $p$-代数 $\mathfrak{g}$ 中，每个 $p$-映射都具有 $x \mapsto x^{[p]} + f(x)$ 的形式，其中 $f$ 是将 $\mathfrak{g}$ 映入其中心的映射，并且关于自同态 $\lambda \mapsto \lambda^p$（作用于 $\mathbf{K}$）是半线性的。更一般地，若 $u$ 是从 $\mathfrak{g}$ 到李 $p$-代数的同态，其中 $\mathfrak{g}', u(x^{[p]}) - (u(x))^{[p]}$ 属于 $\mathfrak{g}'$ 的中心。

## 解答

若 $P,Q$ 是两个 $p$-映射，$\operatorname{ad}(Q(x)-P(x))=0$。它们的和式公理含有同一个李括号多项式 $\Lambda_p(x,y)$，故 $Q-P$ 可加；齐次公理保证 $Q-P$ 对 Frobenius 半线性。反过来，将任意取值于中心的此类半线性映射加到 $P$，三条公理都保持成立。

对李同态 $u$，有
$$
[u(x^{[p]})-(u(x))^{[p]},\,u(y)]
=u((\operatorname{ad}x)^py)-(\operatorname{ad}u(x))^p u(y)=0.
$$
原文最后一问要求 $u$ 是满射，于是差值确在目标的中心。若省去满射，只能断定差值中心化 $u(\mathfrak g)$。例如在特征 $p$ 的域上取 $Ke$ 为交换限制李代数，令 $(ae)^{[p]}=a^p e$，并将 $e$ 送到矩阵李代数 $\mathfrak{gl}_2(K)$ 中的 $E_{12}$，目标采用矩阵 $p$ 次方。差值 $E_{12}$ 不属于目标的中心。

---
