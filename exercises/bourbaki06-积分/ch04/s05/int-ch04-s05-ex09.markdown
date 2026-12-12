## 题面

设 $\mu$ 是 $X = [0,1]$ 上的 Lebesgue 测度；用 $F$ 表示以 $\mathbf{R}$ 为基域、由 $\mu$ -可测的有限数值函数（$X$ 上）所组成的向量空间，赋以逐点收敛拓扑，这使它成为 Hausdorff 局部凸空间。

**a)** 证明 $\mathbf{F}$ 中存在可数稠密子集（在 Banach 空间 $\mathcal{C}(\mathbf{X};\mathbf{R})$（由 $\mathbf{X}$ 上的连续数值函数组成）中取一个稠密序列）。

**b)** 对每个 $x \in \mathbf{X}$，设 $\mathbf{f}(x)$ 是对偶 $\mathrm{F}'$（即 $\mathrm{F}$ 的对偶）中由 $\langle z, \mathbf{f}(x) \rangle = z(x)$（对一切 $z \in \mathrm{F}$）定义的元素。证明当 $\mathrm{F}'$ 赋以弱拓扑 $\sigma(\mathrm{F}', \mathrm{F})$ 时，$\mathbf{f}$ 不是 $\mu$ -可测的，但 $\langle a, \mathbf{f} \rangle$ 是 $\mu$ -可测的（对每个 $a \in \mathrm{F}$）。

## 解答

**a)** $C([0,1];\mathbb R)$ 在上确界范数下可分，例如有理系数多项式稠密。它在 $F$ 的逐点拓扑中也稠密，因为任意有限组点上的任意值都可由连续函数插值实现。在连续函数空间中任取一列范数稠密函数，则此列也在 $F$ 的逐点拓扑中稠密。

**b)** 每个 $f(x)$ 是逐点拓扑上的连续取值泛函，而且 $\langle a,f(x)\rangle=a(x)$，故每个标量复合可测。但是在弱拓扑下，像 $\{f(x):x\in X\}$ 为离散子空间：用 $a=\mathbf 1_{\{x\}}\in F$ 测试，$f(x)$ 的值为一而其余像点值为零。若 $f$ 在某紧集上的限制连续，由紧性该限制的离散像必有限；又 $f$ 单射，故该紧集有限且零测。这与可测性的 Lusin 条件矛盾，故 $f$ 不可测。

---
