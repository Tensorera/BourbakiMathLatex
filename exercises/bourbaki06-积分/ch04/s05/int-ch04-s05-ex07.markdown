## 题面

设 $\mathbf{X}$ 为区间 $[0,1]$（$\mathbf{R}$ 中），并设 $\mathbf{F}$ 为具有标准正交基 $(\mathbf{e}_t)_{0\leqslant t\leqslant 1}$（与 $\mathbf{X}$ 等势）的 Hilbert 空间。

**a)** 证明映射 $\mathbf{f}$（$X$ 到 $F$，满足 $\mathbf{f}(t) = \mathbf{e}_t$，$0 \leqslant t \leqslant 1$）关于 Lebesgue 测度不可测，但 $\mathbf{f}$ 下 $F$ 中每个闭球的逆像均可测，且对每个连续线性形式 $\mathbf{a}'$（$F$ 上），$\langle \mathbf{f}, \mathbf{a}' \rangle$ 都可忽略。

**b)** 设 H 是 X 中一个不可测集（§4 习题 8）；证明若 $\mathbf{g} = \mathbf{f}\varphi_{\mathrm{H}}$，则函数 $\langle \mathbf{g},\mathbf{a}'\rangle$ 对每个连续线性形式 $\mathbf{a}'$（F 上）均可忽略，但数值函数 $|\mathbf{g}|$ 不可测。

## 解答

**a)** 不同基向量距离 $\sqrt2$，故 $f$ 的像为离散子空间。若 $f|_K$ 在紧集上连续，其像是紧离散空间，只含有限个点；$f$ 单射，故 $K$ 有限且零测。这与可测映射的 Lusin 条件矛盾。对任一中心 $u$，有
\[
\|e_t-u\|^2=1+\|u\|^2-2\operatorname{Re}\langle e_t,u\rangle .
\]
$u$ 的基系数非零的指标至多可数，因为平方和有限，且阈值任取正数时超出阈值的项有限。因此在某可数集以外，上列距离为常数。于是闭球的逆像可数或余可数，均可测。每个连续线性形式由某个 Hilbert 向量表示，故标量值也只在可数多个点上可能非零，是可忽略函数。

**b)** 对每个连续线性形式，$\langle g,a'\rangle=\mathbf 1_H\langle f,a'\rangle$ 在同一可数集外为零，故可忽略，不要求 $H$ 可测。而 $\|g\|=\mathbf 1_H$，它不可能可测。

---
