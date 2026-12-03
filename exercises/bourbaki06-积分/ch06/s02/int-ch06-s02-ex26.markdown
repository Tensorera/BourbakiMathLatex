## 题面

设 S、T 是两个紧空间，f 是定义在 S × T 上的有限数值函数。

**a)** 为使映射 $s \mapsto f(s, \cdot)$ （S 到 $\mathbf{R}^{\mathrm{T}}$ 中的）是 S 到空间 $\mathcal{C}(\mathrm{T})$ （赋以拓扑 $\sigma(\mathcal{C}(\mathrm{T}), \mathcal{M}(\mathrm{T}))$ ）中的连续映射，必须且只需 $f$ 有界，且每个部分映射 $f(s, \cdot), f(\cdot, t)$ ( $s \in \mathrm{S}, t \in \mathrm{T}$ ) 都连续。（为证条件充分，先证明 S 在 $s \mapsto f(s, \cdot)$ 下的像 M 对 $\sigma(\mathcal{C}(\mathrm{T}), \mathcal{M}(\mathrm{T}))$ 是紧的。为此，注意 $s \mapsto f(s, \cdot)$ 当 $\mathcal{C}(\mathrm{T})$ 赋以 T 上逐点收敛的拓扑时是连续的；利用 Eberlein 定理（TVS，IV，§5，第 3 号，定理 1）化为证明每个序列 $(f(s_n, \cdot))$ 在 $\mathcal{C}(\mathrm{T})$ 中对 $\sigma(\mathcal{C}(\mathrm{T}), \mathcal{M}(\mathrm{T}))$ 有一个聚点。通过考虑 T 的一个适当商空间（参见习题 10 a)）化为 T 可度量化的情形，并注意，在 $\mathcal{C}(\mathrm{T})$ 中对 T 上逐点收敛拓扑相对紧的子集上，该拓扑与在 T 的稠密子集上逐点收敛的拓扑相同。由此得到 $(f(s_n, \cdot))$ 的一个在 T 上逐点收敛的子序列，并应用 Lebesgue 定理。最后注意，在 M 上拓扑 $\sigma(\mathcal{C}(\mathrm{T}), \mathcal{M}(\mathrm{T}))$ 与逐点收敛的拓扑相同。）

**b)** 假设每个部分映射 $f(s, \cdot), f(\cdot, t)$ 都连续 ( $s \in S$ , $t \in T$ )。证明：对每个正测度 $\mu$ ( $S$ 上的)及每个 $\varepsilon > 0$ ，存在紧子集 $K \subset S$ ，使得 $\mu(S - K) \leqslant \varepsilon$ 且 $f$ 在 $K \times T$ 上的限制连续。（化为 $f$ 有界的情形；应用 a) 与习题 25 c)。）

**c)** 在与 b) 相同的假设下，证明 f 对 S × T 上每个测度 $\nu$ 都可测。（对 $\nu$ 在 S × T 到 S 上的射影下的像应用 b)。）

## 解答

---
