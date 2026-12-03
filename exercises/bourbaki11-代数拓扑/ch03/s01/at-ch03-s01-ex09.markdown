## 题面

如果 X、Y 是拓扑空间，U 是 X 的子集族，则称映射 $f, g: Y \to X$ 为 U-邻近的，如果对于每个 $y \in Y$，存在 $U \in U$，使得 $f(y)$ 和 $g(y)$ 都属于 U；称同伦 $\sigma: Y \times I \to X$ 为 U-小的，如果对于每个 $y \in Y$，存在 $U \in U$，使得 $\sigma(y, t) \in U$ 对所有 $t \in I$ 都成立。

设 X 是 $I^{N}$ 的凸子集 Z 的闭子空间（参见习题 8）；假设 X 是绝对邻域收缩核。

**a)** 设 U 是由 $I^{N}$ 的开子集构成的 X 的覆盖。证明存在 $I^{N}$ 的开凸子集族 V，使得对于每个开集 $v \in V$，存在开集 $u \in U$，满足 $v \cap X \subset u$，并且存在 X 到族 V 的并集中的典范嵌入的连续收缩映射 r。

**b)** 设 Y 是拓扑空间，B 是 Y 的闭子空间。设 $f, g: \mathrm{Y} \to \mathrm{X}$ 是 $\mathcal{V}$-邻近的连续映射，$\sigma: \mathrm{B} \times \mathbf{I} \to \mathrm{X}$ 是 $\mathcal{V}$-小的同伦，且其起点等于 $f|_{\mathrm{B}}$。

证明存在 Y 中 B 的一个邻域 W，以及从子空间 $(\mathbf{Y} \times \{0,1\}) \cup (\mathbf{W} \times \mathbf{I})$（它是 $Y \times I$ 的子空间）到 X 的连续映射 h，使得 $h(y,0) = f(y)$ 和 $h(y,1) = g(y)$ 对所有 $y \in Y$ 都成立，并且 $h(y,t) = \sigma(y,t)$ 对所有 $y \in B$ 和每个 $t \in I$ 都成立。证明存在包含于 W 的 B 的一个邻域 $W'$，使得 $h \mid W' \times I$ 是 $\mathcal{V}$-小同伦。

**c)** 设 $u \colon \mathrm{Y} \to \mathbf{I}$ 是连续映射，满足 $u(y) = 1$ 对 $y \in \mathrm{B}$ 成立，且 $u(y) = 0$ 在 $\mathrm{Y} - \mathrm{W}$ 的某个邻域上成立；置

$$
h ^ {\prime} (y, t) = \left\{ \begin{array}{l l} (1 - u (y)) ((1 - t) f (y) + t g (y)) + u (y) h (y, t) & \text { if } y \in \mathrm{V} \\ (1 - t) f (y) + t g (y) & \text { otherwise. } \end{array} \right.
$$

证明 $h'$ 连续且其像包含于 V。

$d)$ 推出存在同伦 $\widetilde{\sigma}\colon\mathbf{Y}\times\mathbf{I}\to\mathbf{X}$，其起点为 $f$、终点为 $g$，且是 $\mathcal{U}$-小的。

## 解答

---
