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

**a)** 按题设只能保证从 $Z$ 中的邻域收缩到 $X$。事实上，$X=Z=I^{(\mathbf N)}$（有限个坐标非零，带立方体积拓扑）是凸的、因凸延拓为绝对收缩核，却是 $I^{\mathbf N}$ 的稠密真子集。它在任何立方体开邻域中都不闭，而 Hausdorff 空间的收缩核必闭，故原句的环境收缩一般不存在。正确做法是先由绝对邻域收缩性质取 $Z$ 中的邻域收缩 $r:Z\cap O\to X$，其中 $O$ 在立方体中开。利用凸开柱体的邻域基及 $r$ 连续性，给每个 $x\in X$ 选凸开 $V$ 含 $x$、含于 $O$，并使 $r(V\cap Z)$ 落在一个指定 $U\in\mathcal U$。它们组成 $\mathcal V$。

**b)** 至少必须补 $\sigma|_{B\times\{1\}}=g|_B$。此外任意拓扑 $Y$ 也不足：取有两个原点的实线 $Y$（两份实线沿非零点粘合），$B$ 是两个原点的闭离散集，$X=I$ 且 $f=g=0$。在一个原点给足够小的非零凸起同伦，在另一取零，两端同为零且可取 $\mathcal V$-小。任何包含两原点的邻域仍不能分离它们，故在中间时刻不可能有取两个不同实值的连续扩张。

若 $Y$ 可度量，且已补齐终点，在闭集 $(Y\times\{0,1\})\cup(B\times I)$ 上由 $f,g,\sigma$ 给到 $Z$ 的映射。按凸延拓扩到 $Y\times I$。在 $B\times I$ 附近它落在 $r$ 的定义域，故可用管状邻域引理取 $W$；与 $r$ 复合得到 $h$，在全部端点上也有定义。对每个 $b$，其整个轨迹在某个开凸 $V$ 中，再用紧时间因子缩小 $b$ 邻域，可使相邻轨迹全在该 $V$；并起即得 $W'$。

**c)** 令 $u$ 的支集在上述 $W'$（可度量情形由正规性给出），题中分支变量应依 $h$ 的定义域。支集之外公式仅是直线；在支集内 $h$ 的整条轨迹及两个端点落在同一凸 $V$，所以凸组合仍落在 $V\cap Z$。支集外用 $f,g$ 的邻近性控制直线，且跨边界连续。这给所述 $h'$。若仅要求 $u$ 在 $Y\setminus W$ 附近为零，而在 $W$ 内又无共同凸片控制，则不能从两点分别落在不同凸片推出组合仍在其并内。

**d)** 在上述修正下 $r h'$ 是延拓 $\sigma$ 的 $\mathcal U$-小同伦，因每一 $V$ 的 $r$ 像在某一 $U$。若只要求本问字面中的连接及小性，不要求延拓 $\sigma$，则对任意 $Y$ 直接用 $r((1-t)f+tg)$，无需 (b)、(c)。

---
