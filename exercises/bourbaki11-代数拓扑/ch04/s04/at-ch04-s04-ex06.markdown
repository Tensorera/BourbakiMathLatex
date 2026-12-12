## 题面

设 X 是道路连通的拓扑空间，G 是连续作用于 X 上的群，且 x 是 X 中满足 $g \cdot x = x$（对所有 $g \in G$）的点。记 p 为从 X 到 X/G 的典范映射。设 H 是群胚，且 $\varphi: \varpi(X) \to H$ 是群胚态射。假设对于每条道路 $c$，它在 $\mathrm{X}$ 上，并且对于每个 $g\in \mathrm{G}$，都有 $\varphi ([g\cdot c]) = \varphi ([c])$，并且对于每个圈 $c\in \Omega_x(\mathrm{X})$，都有 $\varphi ([c]) = e_{\varphi (x)}$。

设 $c_{1}$ 和 $c_{2}$ 是 X 中的道路，使得 $p \circ c_{1}$ 与 $p \circ c_{2}$ 具有相同的起点和相同的终点。证明 $\varphi([c_{1}]) = \varphi([c_{2}])$。

## 解答

对每个 $y\in X$，取一条 $x$ 到 $y$ 的道路 $d_y$。$\varphi([d_y])$ 与选择无关，因为任意两条这样的道路的差给出基于 $x$ 的圈，而其像为单位元。因为 $gx=x$ 且 $\varphi([gd_y])=\varphi([d_y])$，这个箭头只依赖 $y$ 所在的轨道（其终点对象也相同）。对任一道路 $c:y\to z$，$d_y c d_z^{-1}$ 是基于 $x$ 的圈，故
$$
\varphi([d_y])\,\varphi([c])\,\varphi([d_z])^{-1}=e_{\varphi(x)}
$$
（按道路先后次序书写复合）。这决定 $\varphi([c])$ 只由 $y,z$ 的轨道决定。应用于 $c_1,c_2$ 即得结论。

---
