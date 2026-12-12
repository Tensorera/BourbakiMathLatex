## 题面

设 $(\mathbf{T}_i)_{i\in I}$ 是一族 Radon 拓扑空间，$\mathbf{T}$ 是该族的和空间。若 $\operatorname{Card}(\mathbf{I})$ 是 Ulam 基数，则拓扑空间 $\mathbf{T}$ 是 Radon 空间（证明：对每个正的、有界的可数可加函数 $m$（在 $\mathbf{T}$ 的 Borel σ-集环上），存在可数子集 $J$（$I$ 的），使得 $m(\bigcup_{i \in I - J} \mathbf{T}_i) = 0$）。

## 解答

令 $m$ 为和空间 $T$ 上的任意有界正 Borel 测度。因为每个 $\bigcup_{i\in J}T_i$ 开且闭，$\eta(J)=m(\bigcup_{i\in J}T_i)$ 定义在 $\mathfrak P(I)$ 上，且是负担。$|I|$ 为 Ulam 型，故 $\eta$ 是原子的；其正点质量指标只有至多可数个，记为 $J_0$。于是 $m(\bigcup_{i\notin J_0}T_i)=0$。

任取 Borel 集 $A\subset T$，先选 $J_0$ 的有限子集，使对应各分量在 $A$ 内的质量和与 $m(A)$ 相差任意小。每个被选分量为 Radon 空间，故可从 $A\cap T_i$ 内选紧集，在该分量中逼近其质量。有限个这样的紧集在 $T$ 中的并是 $A$ 的紧子集，其质量任意接近 $m(A)$。所以 $m$ 内正则，而 $m$ 任意，$T$ 为 Radon 空间。

---
