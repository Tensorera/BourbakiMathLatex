## 题面

设 $f$ 是定义在 $\mathbf{R}$ 上的数值函数。证明若对每个 $x \in \mathbf{R}$ 有 $\liminf_{y \to x, y \geqslant x} f(y) \geqslant f(x)$，则 $f$ 对每个测度 $\mu$ 都是 $\mu$ -可测的（$\mathbf{R}$ 上的）。

## 解答

固定实数 $a$。若 $x\in U=\{f>a\}$，所给右侧下极限条件使某个半开区间 $[x,x+\delta[$ 包含于 $U$。设 $O$ 为 $U$ 在通常实直线中的内部。若 $x\in U\setminus O$，就有 $]x,x+\delta[\subset O$，因而 $x$ 是 $O$ 的某个开区间分支的左端点（若它在分支内便在 $O$）。$O$ 至多有可数个分支，因为每个含不同的有理数。因此 $U$ 是通常开集与至多可数个点的并，为 Borel 集。对每个阈值成立，故 $f$ 为 Borel 数值函数，从而对实直线上任意 Radon 测度都可测。对复测度可用其全变差。

---
