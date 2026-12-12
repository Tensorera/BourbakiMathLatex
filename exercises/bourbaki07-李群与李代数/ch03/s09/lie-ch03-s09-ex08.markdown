## 题面

**第 8 题** ¶

设 G 是有限维连通实李群, g 是其李代数, n 是 g 的最大幂零理想, 且 h = [g, g] + n.

**(a)** $\mathfrak{h}$ 是 $\mathfrak{g}$ 的特征理想; $\mathfrak{h}$ 的根为 n; 对所有 $n$$x \in \mathfrak{h}$, $\operatorname{Tr} \operatorname{ad}_{\mathfrak{h}} x = 0$; 对于 $l$$\mathfrak{g}$ 的每个 Levi 截面 l, $\mathfrak{h} = l + n$.

**(b)** 假设 G 是单连通的. 令 Z 为其中心, H 为李代数为 b 的 G 的李子群, $\phi$ 为从 G 到 G/H 的典范态射. 则 $\phi(Z)$ 在 G/H 中是离散的. (群 G 是半单李群 S 与其根 R 的半直积. 令 $z \in Z$. 则 $z = y^{-1}x$, 其中 $x \in R$, y 属于 S 的中心. 存在整数 p, 使 $Ad_{q}y$ 的特征值, 从而 $Ad_{q}x$ 的特征值也是 p 次单位根 (练习 7). 推出若 N 是李代数为 n 的 G 的李子群, 则 R 中存在 e 的一个邻域 U, 满足 U = UN = NU,

$$
\mathrm{Z} \cap (\mathrm{SU}) \subset \mathrm{SN} = \mathrm{H}.
$$

**(c)** 现在不再假设 G 是单连通的. 令 H 为李代数为 b 的 G 的积分子群. 证明 H 是 G 的幺模正规李子群, 具有幂零根, 且 G/H 是交换的. (使用 (a) 和 (b).)

**(d)** 推出若  在 G 中稠密, 则 G 的根是幂零的.

## 解答

**(a)** 记 $\mathfrak r$ 为 $\mathfrak g$ 的根基。本书半单分解及根基定理给出 $[\mathfrak g,\mathfrak r]\subset\mathfrak n$，以及 $\mathfrak n\subset\mathfrak r$。故对任一 Levi 因子 $\mathfrak l$，
$$
[\mathfrak g,\mathfrak g]+\mathfrak n=\mathfrak l+\mathfrak n .
$$
这是特征理想，因为导出代数与最大幂零理想均特征。其商掉 $\mathfrak n$ 后为半单代数 $\mathfrak l$，故其根基正为 $\mathfrak n$。在 $\mathfrak l$ 上，伴随迹是线性特征，而 $\mathfrak l$ 是完美的，故迹为零。在 $\mathfrak n$ 上，$\operatorname{ad}_{\mathfrak h}x$ 将全空间送到 $\mathfrak n$，在 $\mathfrak n$ 上又因幂零而幂零，所以迹亦零。

**(b)** 用单连通 Levi 分解 $G=S\ltimes R$。相应于 $\mathfrak n$ 的连通正常积分子群 $N$ 在此闭，$R/N$ 是单连通交换李群，即向量群，且 $H=SN$。若 $z$ 中央，写成 $z=y^{-1}x$（$y\in S,x\in R$）；投影到 $S$ 给 $y\in Z(S)$，且 $\operatorname{Ad}_{\mathfrak g}x=\operatorname{Ad}_{\mathfrak g}y$。由第 7 题，某个与 $z$ 无关的 $p$ 使这些特征值都为 $p$ 次单位根。

对 $R$ 的伴随作用用 Lie 定理在 $\mathfrak g_{\mathbb C}$ 上同时三角化（先对 Lie 代数，再用 $R$ 连通性）。$\operatorname{Ad}(N)$ 的对角项皆为 $1$，因为 $\operatorname{ad}_{\mathfrak g}(\mathfrak n)$ 为幂零算子（先送入理想 $\mathfrak n$，再在其中迭代）。若 $xN$ 充分接近 $N$，可写 $x=\exp(u)n$，其中 $u\in\mathfrak r$ 小、$n\in N$（从 $\mathfrak r$ 的一个补空间作局部截面）。故 $\operatorname{Ad}(x)$ 的特征值正是 $\exp(\operatorname{ad}u)$ 的特征值。缩小 $u$ 的范围，落在单位附近的 $p$ 次根只有 $1$，且小算子的特征值指数为 $1$ 仅当该特征值为 $0$。故 $\operatorname{ad}_{\mathfrak g}u$ 幂零。

这里 $\mathfrak r$ 内伴随作用幂零的元素恰为 $\mathfrak n$：用上述三角化，它们是所有伴随权的共同零空间。这个空间为 $\mathfrak g$ 的理想，因为 $\mathfrak g$ 的连通伴随作用保持 $\mathfrak r$、置换其有限多个伴随权，故逐个固定这些权；再微分即可。对该共同零空间应用 Engel 定理，得它为幂零理想，反向 $\mathfrak n$ 已知包含。因此 $u\in\mathfrak n$，于是 $x\in N$。取 $R/N$ 中相应的单位邻域并在 $R$ 中取全原像 $U$，有 $U=UN=NU$，且 $Z\cap SU\subset SN=H$。故 $\phi(Z)$ 的单位孤立，平移知它离散。

**(c)** 用单连通覆盖 $\widetilde G\to G$，其核为中央离散群 $D$。在 $\widetilde G$ 中先有闭正规子群 $\widetilde H=SN$。由 (b)，$D$ 在 $\widetilde G/\widetilde H$ 中的像是离散子群（故闭），所以 $\widetilde H D$ 闭。它在 $G$ 的像 $H$ 因而闭且正规，为指定 Lie 代数的连通积分子群。由 (a) 及连通群的伴随行列式判准，$H$ 幺模；其连通根基的 Lie 代数为 $\mathfrak n$，故群也幂零（其单连通覆盖是幂零 BCH 群）。$G/H$ 连通而 Lie 代数交换，故为交换群。

**(d)** 原文条件为 $(G,G)$ 在 $G$ 中稠密。由 (c)，它包含在闭子群 $H$ 中，故 $H=G$。因此 $G$ 的根基就是 $H$ 的根基，已知幂零。

---
