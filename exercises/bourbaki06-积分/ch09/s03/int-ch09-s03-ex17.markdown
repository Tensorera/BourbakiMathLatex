## 题面

设 $\mathbf{T}$ 是一个拓扑空间。

**a)** 设 $m$ 是 $\mathfrak{B}(\mathbf{T})$ 到 $\mathbf{R}_+$ 中的一个可数可加映射。假设存在一个 Borel 子集的序列 $(\mathbf{T}_n)_{n\in \mathbf{N}}$（$\mathbf{T}$ 的），使得 $\mathbf{T} = \bigcup_{n\in \mathbf{N}}\mathbf{T}_n$，$m(\mathbf{T}_0) = 0$

并且子空间 $\mathbf{T}_n$（$\mathbf{T}$ 的）对每个 $n \geqslant 1$ 都是 Radon 的。证明存在一个有界正测度 $\mu$（在 $\mathbf{T}$ 上），使得 $m(\mathbf{A}) = \mu^{\bullet}(\mathbf{A})$（对每个 Borel 子集 $\mathbf{A}$（$\mathbf{T}$ 的））（可以借助 No. 3 的 Prop. 2 的推论，化为这些 $\mathbf{T}_n$ 两两不相交的情形）。

**b)** 把上一结果推广到如下情形：集合 $T_{n}$（对 $n \geqslant 1$）不再假设是 Borel 的，而只是 T 中普遍可测的（按 No. 3 的 Prop. 2 的方式论证）。

**c)** 每个是一个可度量化紧子空间序列之并的拓扑空间都是 Radon 的。

## 解答

**a)** 固定 Borel 集 $A\subset T$ 和 $\varepsilon>0$。有限个 $T_1,\ldots,T_N$ 在 $A$ 中已覆盖除去测度小于 $\varepsilon/2$ 的部分，因为这些并递增，且 $T_0$ 为零集。将 $m$ 限制到每个 $T_n$ 的 Borel $\sigma$-代数，由 Radon 性质在 $A\cap T_n$ 内取紧集 $K_n$，使 $m((A\cap T_n)\setminus K_n)<\varepsilon/(2N)$。不必先使 $T_n$ 不交，因为余集的测度可由这些误差之和控制。有限并 $\bigcup_{n\le N}K_n$ 是 $A$ 的紧子集，质量与 $m(A)$ 相差小于 $\varepsilon$。故 $m$ 内正则，本节第 2 号内正则表示定理即给出有界正测度 $\mu$ 与 $m(A)=\mu^\bullet(A)$。

**b)** 一个只对 Radon 测度定义的普遍可测性，在此无需用于尚未证明内正则的 $m$。对每个 $n\ge1$，取包含 $T_n$ 的 Borel 包络 $C_n$，使 $m(C_n)$ 在所有 Borel 上集的质量中最小；取任意趋向下确界的上集的交即可。$C_n\setminus T_n$ 中的每个 Borel 集必为零测度，否则从 $C_n$ 删去它可减小质量。对 $T_n$ 的 Borel 集 $B\cap T_n$（$B$ 为 $T$ 的 Borel 集），置 $J_n(B\cap T_n)=m(B\cap C_n)$，由上述零集性质知它良定义。对不交的迹集，可将所选代表 $B$ 逐次删去此前代表，使它们不交，迹集不变，故 $J_n$ 可数可加。它有界，且对 $T_n$ 的紧集 $K$ 有 $J_n(K)=m(K)$，因 $K$ 在 $T$ 中闭。由 $T_n$ 的 Radon 性，可取递增紧集 $K_{n,j}\subset T_n$，其 $m$ 质量趋于 $J_n(T_n)=m(C_n)$。所以 $S_n=\bigcup_jK_{n,j}$ 满足 $m(C_n\setminus S_n)=0$。于是 $\bigcup_n S_n$ 的补集包含于 $T_0$ 和这些 Borel 零集之并，故亦为 Borel 零集。各 $K_{n,j}$ 作为 Radon 空间 $T_n$ 的闭子空间仍为 Radon，故化为 a) 的情形，得到同样的测度。这个论证只用了各 $T_n$ 的 Radon 性，因而也涵盖所述普遍可测情形。

**c)** 若 $T$ 是可数个紧可度量子空间的并，这些子空间在 Hausdorff 的 $T$ 中是闭 Borel 集，且作为紧可度量空间都是 Radon。对任意有限正 Borel 测度应用 a)（令 $T_0=\varnothing$），得到内正则性，故 $T$ 是 Radon 空间。

---
