## 题面

¶ a) 对应 (G, X, Y) 是逆紧的，当且仅当对每个拓扑空间 Z 及每个图像 E 在 Z × X 中为闭的对应 (E, Z, X)，图像 G $\circ$ E 在 Z × Y 中是闭的。为证条件必要，注意 G $\circ$ E 是 (E × Y) ∩ (Z × G) 在 $\iota_{\mathbf{Z}} \times \mathrm{pr}_{2} : \mathbf{Z} \times \mathbf{G} \to \mathbf{Z} \times \mathbf{Y}$ 下的像。为证充分性，设 $\delta_{\mathbf{Y}}$ 为对角映射 $\mathbf{Y} \to \mathbf{Y} \times \mathbf{Y}$；证明：对每个子集 $\mathbf{F}$（$(\mathbf{Z} \times \mathbf{Y}) \times \mathbf{X}$ 的），$\mathbf{G} \circ \mathbf{F}$ 在映射

$$
\iota_ {\mathbf {Z}} \times \delta_ {\mathbf {Y}}: \mathbf {Z} \times \mathbf {Y} \rightarrow \mathbf {Z} \times \mathbf {Y} \times \mathbf {Y}
$$

下的逆像，是在映射 $(y, z) \to (z, y)$ 之下、集

$$
\operatorname{pr} _ {2 3} (\overline {{{\mathrm{F}}}} \cap (\mathrm{G} \times \mathrm{Z})),
$$

的像，其中 $\mathbf{F}$ 是 $\mathbf{F}$ 在映射 $(z, y, x) \to (x, y, z)$ 下的像。b) 由 a) 推出：两个逆紧对应的复合是逆紧对应。

c) 设 $(\mathbf{G},\mathbf{X},\mathbf{Y})$ 为逆紧对应。证明：若 $\mathbf{X}$ 是豪斯多夫的，则 $\mathbf{G}$ 在 $\mathbf{X} \times \mathbf{Y}$ 中是闭的。

## 解答

**(a)** 若 $\operatorname{pr}_2:G\to Y$ 逆紧，对任意 $Z$，映射 $\mathrm{id}_Z\times\operatorname{pr}_2$ 闭。因 $E$ 闭，$(E\times Y)\cap(Z\times G)$ 在 $Z\times G$ 中闭，其像 $G\circ E$ 亦闭。

反之取任意 $Z$ 以及 $Z\times G$ 的闭集 $D$。在 $Z\times X\times Y$ 中取闭集 $F$ 与 $Z\times G$ 的交等于 $D$。重排因子，把 $F$ 当作从 $Z\times Y$ 到 $X$ 的闭对应。假设给 $G\circ F$ 在 $Z\times Y\times Y$ 中闭。沿连续映射 $(z,y)\mapsto(z,y,y)$ 的逆像为
$\{(z,y):\exists x,\ (z,x,y)\in F,\ (x,y)\in G\}$，
即 $D$ 经 $\mathrm{id}_Z\times\operatorname{pr}_2$ 的像。因此该映射闭，而第二投影本来连续，故逆紧。

**(b)** 若 $G,H$ 是相继的逆紧对应，则对任意闭图 $E$，先得 $G\circ E$ 闭，再得 $H\circ(G\circ E)$ 闭。由结合律及 (a)，$H\circ G$ 逆紧。

**(c)** 取从 $X$ 到自身的闭对角对应 $E=\Delta_X$（Hausdorff 性）。由 (a) $G=G\circ\Delta_X$ 闭。

---
