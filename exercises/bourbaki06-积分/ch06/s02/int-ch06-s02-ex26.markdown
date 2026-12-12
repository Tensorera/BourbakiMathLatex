## 题面

设 S、T 是两个紧空间，f 是定义在 S × T 上的有限数值函数。

**a)** 为使映射 $s \mapsto f(s, \cdot)$ （S 到 $\mathbf{R}^{\mathrm{T}}$ 中的）是 S 到空间 $\mathcal{C}(\mathrm{T})$ （赋以拓扑 $\sigma(\mathcal{C}(\mathrm{T}), \mathcal{M}(\mathrm{T}))$ ）中的连续映射，必须且只需 $f$ 有界，且每个部分映射 $f(s, \cdot), f(\cdot, t)$ ( $s \in \mathrm{S}, t \in \mathrm{T}$ ) 都连续。（为证条件充分，先证明 S 在 $s \mapsto f(s, \cdot)$ 下的像 M 对 $\sigma(\mathcal{C}(\mathrm{T}), \mathcal{M}(\mathrm{T}))$ 是紧的。为此，注意 $s \mapsto f(s, \cdot)$ 当 $\mathcal{C}(\mathrm{T})$ 赋以 T 上逐点收敛的拓扑时是连续的；利用 Eberlein 定理（TVS，IV，§5，第 3 号，定理 1）化为证明每个序列 $(f(s_n, \cdot))$ 在 $\mathcal{C}(\mathrm{T})$ 中对 $\sigma(\mathcal{C}(\mathrm{T}), \mathcal{M}(\mathrm{T}))$ 有一个聚点。通过考虑 T 的一个适当商空间（参见习题 10 a)）化为 T 可度量化的情形，并注意，在 $\mathcal{C}(\mathrm{T})$ 中对 T 上逐点收敛拓扑相对紧的子集上，该拓扑与在 T 的稠密子集上逐点收敛的拓扑相同。由此得到 $(f(s_n, \cdot))$ 的一个在 T 上逐点收敛的子序列，并应用 Lebesgue 定理。最后注意，在 M 上拓扑 $\sigma(\mathcal{C}(\mathrm{T}), \mathcal{M}(\mathrm{T}))$ 与逐点收敛的拓扑相同。）

**b)** 假设每个部分映射 $f(s, \cdot), f(\cdot, t)$ 都连续 ( $s \in S$ , $t \in T$ )。证明：对每个正测度 $\mu$ ( $S$ 上的)及每个 $\varepsilon > 0$ ，存在紧子集 $K \subset S$ ，使得 $\mu(S - K) \leqslant \varepsilon$ 且 $f$ 在 $K \times T$ 上的限制连续。（化为 $f$ 有界的情形；应用 a) 与习题 25 c)。）

**c)** 在与 b) 相同的假设下，证明 f 对 S × T 上每个测度 $\nu$ 都可测。（对 $\nu$ 在 S × T 到 S 上的射影下的像应用 b)。）

## 解答

**a)** 弱连续给出两个切片连续，且紧像弱有界、故范数有界。反之，行函数族 $M=\{f(s,\cdot):s\in S\}$ 在逐点拓扑下紧。取其中一列，以这些行函数定义 $T$ 的可度量紧商 $T_1$。该列的逐点闭包仍在 $M$，也仍在 $T_1$ 的纤维上常值，故是 $T_1$ 上连续函数的逐点紧集。在 $T_1$ 的可数稠密子集上的坐标分离这个紧集的点，故使其可度量，遂可取逐点收敛子列。全局有界和支配收敛使该子列也弱收敛于同一连续函数。由 Eberlein 定理，$M$ 相对弱紧；$M$ 逐点紧而闭，故弱闭。于是两个拓扑在 $M$ 上一致。原映射逐点连续，故弱连续。

**b)** 闭集 $S_n=\{s:\sup_{t\in T}|f(s,t)|\le n\}$ 递增覆盖 $S$，选 $n$ 使补集测度足够小。在 $S_n\times T$ 上用 (a)，行函数映射弱连续。由习题 25(c) 该映射强可测，再由 Lusin 取大紧集 $K\subset S_n$，其上行函数关于范数连续。求值映射 $C(T)\times T\to\mathbf R$ 连续，故 $f|_{K\times T}$ 连续。

**c)** 以 $|\nu|$ 在 $S$ 上的投影作为 (b) 的测度。$K\times T$ 的补测度可任意小，正是 Lusin 可测性。

---
