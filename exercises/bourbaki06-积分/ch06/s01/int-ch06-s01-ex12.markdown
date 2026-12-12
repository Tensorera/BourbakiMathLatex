## 题面

设 $\mu$ 是 $T = [0,1]$ 上的 Lebesgue 测度，并设 $F$ 是一个 Hilbert 空间，具有标准正交基 $(\mathbf{e}_t)_{t \in T}$，与 $T$ 等势。

**a)** 设 $\mathbf{f}$ 是映射 $t \mapsto \mathbf{e}_t$，从 $\mathrm{T}$ 到 $\mathrm{F}$ 中。试证 $\mathbf{f}$ 是标量 $\mu$-可忽略的，但不是 $\mu$-可测的（当 $\mathrm{F}$ 赋以弱拓扑 $\sigma(\mathrm{F}, \mathrm{F}')$ 时；更不用说当 $\mathrm{F}$ 赋以其原拓扑时了）。

**b)** 设 A 是 T 中的一个不可测集（第 IV 章 §4，习题 8）；试证函数 $\mathbf{g} = \mathbf{f}\varphi_{\mathrm{A}}$ 是标量 $\mu$-可忽略的，但数值函数 $|\mathbf{g}|$ 不是 $\mu$-可测的。

## 解答

**a)** 任一 $z\in F$ 的非零基坐标至多可数，所以 $\langle e_t,z\rangle=0$ 几乎处处。若 $t\mapsto e_t$ 在紧集 $K$ 上弱连续，则对每个 $s\in K$，坐标 $e_s$ 的测试恰为 $\mathbf1_{\{s\}}$，故 $s$ 在 $K$ 中孤立。紧离散空间有限，$K$ 只能是零测集，这与 Lusin 可测性矛盾。原拓扑可测会蕴含弱可测，因此也不成立。

**b)** 每个标量测试仍只在可数集上可能非零，而 $\|g\|=\mathbf1_A$，由 $A$ 的选取不可测。

---
