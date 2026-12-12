## 题面

设 $\mathrm{F}, \mathrm{G}$ 是处于对偶中的两个向量空间，且 $\sigma(\mathrm{F}, \mathrm{G})$ 是 Hausdorff 的。证明：如果 $\mathcal{T}$ 是一个与 $\mathrm{F}$ 的向量空间结构相容的 Hausdorff 拓扑，并且粗于 $\sigma(\mathrm{F}, \mathrm{G})$ （但先验地未必局部凸），那么 $\mathcal{T} = \sigma(\mathrm{F}, \mathrm{G}_1)$ ，其中 $\mathrm{G}_1$ 是 G 的一个向量子空间，它在拓扑 $\sigma(\mathrm{G},\mathrm{F})$ 中稠密。（在 F 上考虑这样的局部凸拓扑 $T_{1}$ ：其 0 的一个基本邻域系由 T 中那些闭的、凸的、均衡的且为 $\sigma(\mathrm{F},\mathrm{G})$ 之 0 邻域的集组成。）由此推出：如果 $T_{0}$ 是向量空间 E 上的一个 Hausdorff 局部凸拓扑，它在 E 上的 Hausdorff 局部凸拓扑所成之集中是极小的（II, 第 85 页, 习题 13），那么它在由与 E 的向量空间结构相容的 Hausdorff 拓扑（无论局部凸与否）所成之集中也是极小的。

## 解答

记给定的较粗向量拓扑为 $\tau$。给任意 $\tau$ 零邻域 $V$，取开对称 $\tau$ 零邻域 $U$，使 $U+U+U\subset V$。由于 $\tau\subset\sigma(F,G)$，$U$ 包含某个弱零邻域，因而包含一个有限余维向量子空间 $H$。令 $K=\overline H^\tau$，则 $K$ 是闭子空间，且 $K\subset U+U$（任意闭包点加上小邻域 $U$ 会碰到 $H$）。商 $F/K$ 带 $\tau$ 的商拓扑，是有限维 Hausdorff 拓扑向量空间，故有通常拓扑。商映射为 $q$，有 $q^{-1}(q(U))=U+K\subset V$。在 $q(U)$ 内取闭绝对凸的零邻域，其全原像是包含于 $V$ 的 $\tau$ 闭绝对凸零邻域，并且由有限多个 $\tau$ 连续实线性型的不等式定义。

令 $G_1$ 为全体 $\tau$ 连续线性型；它含于 $G$ 的像，因为 $\tau$ 较粗而弱拓扑的连续对偶是给定对偶（按对偶空间通常的像作识别）。上述构造表明 $\tau=\sigma(F,G_1)$。其 Hausdorff 性意味着 $G_1$ 在 $F$ 上的零化子为零，故 $G_1$ 在 $\sigma(G,F)$ 中稠密（若 $G$ 对 $F$ 的对偶不分离，同样由有限坐标线性代数得出）。若 $G$ 含配对零化子，用其全逆像作为 $G_1$ 即无须作识别。

若 $\tau_0$ 是极小 Hausdorff 局部凸拓扑，$\sigma(E,E'_{\tau_0})$ 是较粗的 Hausdorff 局部凸拓扑，故两者等同。任一更粗的 Hausdorff 向量拓扑由上段自动局部凸，故由极小性仍等于 $\tau_0$。

---
