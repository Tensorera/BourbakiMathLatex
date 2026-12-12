## 题面

设 B 是拓扑空间，$u \colon \mathrm{X} \to \mathbf{I}$ 是连续映射，且 $\mathrm{A} = u^{-1}(0)$。

**a)** 证明从 $X \times I$ 到自身的映射 p（由 $p(x,t) = (x,tu(x))$ 给出）是闭映射。

**b)** 设 Y 是拓扑空间，$\sigma\colon\mathrm{X}\times\mathbf{I}\to\mathrm{Y}$ 是在 A 上固定的同伦。令 $\tau\colon\mathrm{X}\times\mathbf{I}\to\mathrm{Y}$ 为由 $\tau(x,t)=\sigma(x,\inf(1,t/u(x)))$（当 $u(x)>0$ 时）以及 $\tau(x,t)=\sigma(x,1)$（否则）给出的映射。证明 $\tau$ 连续。

**c)** 设 C 是 X 的子空间；假设对 (X, C) 同伦扩张性质成立。设 $f \colon \mathrm{X} \to \mathrm{Y}$ 是连续映射，$\sigma \colon \mathrm{C} \times \mathbf{I} \to \mathrm{Y}$ 是起点为 $f \mid \mathrm{C}$ 且在 $\mathrm{A} \cap \mathrm{C}$ 上固定的同伦。证明存在同伦 $\tau \colon \mathrm{X} \times \mathbf{I} \to \mathrm{Y}$，其起点为 $f$，延拓 $\sigma$，且在 $\mathrm{A}$ 上固定。

## 解答

**a)** 应读作 $X$ 为给定空间。对闭 $F\subset X\times I$，在 $X\times I_s\times I_t$ 取闭子集
$$
\{(x,s,t):(x,s)\in F,\quad t=s u(x)\}.
$$
向 $(x,t)$ 投影，消去紧变量 $s$，投影闭，所得正是 $p(F)$。故 $p$ 闭。

**b)** 在 $u>0$ 处公式直接连续。若 $a\in A$，$\sigma(\{a\}\times I)$ 是一个点；对它的任意开邻域，管状邻域引理给 $a$ 的邻域，其所有时间的 $\sigma$ 值都在此开集中。因 $\tau$ 只重选时间，这给其在 $u=0$ 点的连续性。

**c)** 在 $C$ 上用 (b) 把 $\sigma$ 加速到 $\rho(c,t)=\sigma(c,\min(1,t/u(c)))$，在 $A\cap C$ 取常值。它仍以 $f|_C$ 出发。按同伦扩张性质延为 $H:X\times I\to Y$，以 $f$ 出发。再令 $\tau(x,t)=H(x,t u(x))$。在 $A$ 此式固定为 $f$，在 $C$ 恢复 $\sigma$，且连续，故得结论。

---
