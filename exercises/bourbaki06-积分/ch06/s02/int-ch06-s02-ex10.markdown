## 题面

设 K 是紧空间。对 K 的每个 Hausdorff 商空间 $K_{1}$，把 Banach 空间 $\mathcal{C}(K_{1})$ 等同于 $\mathcal{C}(K)$ 的一个闭子空间，借助的是单射 $f \mapsto f \circ \pi$，其中 $\pi$ 是 K 到 $K_{1}$ 上的典范映射。

**a)** 设 $u$ 是 $\mathcal{C}(\mathrm{K})$ 到拟完备 Hausdorff 局部凸空间 $\mathrm{F}$ 中的连续线性映射。为使 $u$ 把 $\mathcal{C}(\mathrm{K})$ 的单位球变为 $\mathrm{F}$ 中对 $\sigma(\mathrm{F},\mathrm{F}')$ 相对紧的子集，只需：对每个可度量化商空间 $\mathrm{K}_1$（$\mathrm{K}$ 的），$u$ 在 $\mathcal{C}(\mathrm{K}_1)$ 上的限制具有该性质。（利用 Eberlein 定理（TVS，IV，§5，第 3 号，定理 1），并注意每个序列 $(f_n)$（在 $\mathcal{C}(\mathrm{K})$ 中）都含于某个子空间 $\mathcal{C}(\mathrm{K}_1)$，其中 $\mathrm{K}_1$ 是 $\mathrm{K}$ 的可度量化商空间；为此，考虑连续映射 $x \mapsto (f_n(x))$（$\mathrm{K}$ 到 $\mathbf{R}^{\mathbf{N}}$ 中的）。）

**b)** 对 K 的每个 Hausdorff 商空间 $K_{1}$，$\mathcal{C}(K_{1})$ 到 $\mathcal{C}(K)$ 中的典范单射的转置是映射 $\mu\mapsto\pi(\mu)$（$\mathcal{M}(K)$ 到 $\mathcal{M}(K_{1})$ 中的映射）。用 $(\mathcal{M}(\mathrm{K}))'$ 表示 Banach 空间 $\mathcal{M}(\mathrm{K})$（即 $\mathcal{C}(\mathrm{K})$ 的双对偶）的对偶。为使 $\mathcal{M}(\mathrm{K})$ 的子集 A 对 $\sigma(\mathcal{M}(\mathrm{K}),(\mathcal{M}(\mathrm{K}))')$ 相对紧，必要且充分的是：对 K 的每个可度量化商空间 $K_{1}$，A 在 $\mathcal{M}(\mathrm{K}_{1})$ 中的典范像对 $\sigma(\mathcal{M}(\mathrm{K}_{1}),(\mathcal{M}(\mathrm{K}_{1}))')$ 相对紧。（注意 A 是强有界的；于是可设 A 是凸的、均衡的且对淡拓扑 $\sigma(\mathcal{M}(\mathrm{K}),\mathcal{C}(\mathrm{K}))$ 闭（在 $\mathcal{M}(\mathrm{K}_{1})$ 中应用第 IV 章 §7 习题 10）；因此 A 是对偶 $F'$（某个 Banach 空间 F 的对偶）的单位球在一个连续线性映射 u（$\mathcal{C}(\mathrm{K})$ 到 F 中的）的转置下的像（考虑 A 在 $\mathcal{C}(\mathrm{K})$ 中的极）；然后应用 a）。）

## 解答

**a)** 任取单位球中的序列 $(f_n)$。连续映射 $x\mapsto(f_n(x))_n$ 的像 $K_1$ 是可度量紧 Hausdorff 商，而且每个 $f_n$ 属于所识别的 $C(K_1)$。故 $(u(f_n))$ 有弱聚点。$F$ 拟完备，由 Eberlein 定理，单位球像相对弱紧。

**b)** 转置的公式由 $\int(g\circ\pi)d\mu=\int g\,d\pi(\mu)$；推前为 Banach 空间间的有界算子，所以必要性立即成立。反之，假设所有可度量商中的像相对弱紧。每个 $f\in C(K)$ 经过一个可度量商，故 $\{\mu(f):\mu\in A\}$ 有界；一致有界原理给出 $A$ 的变差范数有界。将 $A$ 换成其淡闭绝对凸包。各商中的新像仍处于原像的闭绝对凸包内，后者弱紧且淡闭（弱紧凸包定理）。

令 $E$ 为 $C(K)$ 按半范数 $p(f)=\sup_{\mu\in A}|\mu(f)|$ 分离后的完备化，$u:C(K)\to E$ 为典范连续映射。由双极定理及完备化，$u'$ 将 $E'$ 的单位球映为恰好 $A$。对每个可度量商，$(u|_{C(K_1)})'$ 的单位球像就是推前的 $A$，故由弱紧算子的转置定理，该限制是弱紧算子。(a) 给出 $u$ 弱紧，再用同一定理得 $u'$ 弱紧，因而 $A$ 相对弱紧。

---
