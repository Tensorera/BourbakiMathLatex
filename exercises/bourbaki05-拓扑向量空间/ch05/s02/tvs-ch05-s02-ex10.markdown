## 题面

设 $\mathbf{E}$ 是满足第一可数公理的无穷维实希尔伯特空间，$(e_n)_{n\geqslant 1}$ 是 $\mathbf{E}$ 的一个标准正交基。

**a)** 设 $\mathbf{A}$ 是由所有点 $e_n / n$（在 $\mathbf{E}$ 中）组成的集的闭均衡凸包。证明 $\mathbf{A}$ 是紧的，且不存在 $\mathbf{A}$ 在点 0 处的任何闭支撑超平面，但存在过 0 的直线 $\mathbf{D}$ 使得 $\mathbf{D} \cap \mathbf{A} = \{0\}$。

**b)** 设 $\mathbf{F}$ 是希尔伯特和 $\mathbf{E} \oplus \mathbf{R}$，$e_0$ 是一个与诸 $e_n$（$n \geqslant 1$）一起构成 $\mathbf{F}$ 的标准正交基的向量。若 $\mathbf{B}$ 是 $\{e_0\} \cup \mathbf{A}$ 的闭凸包，证明：存在一个闭线段 $\mathbf{L}$（在 $\mathbf{F}$ 中，以 0 为中点），使得 $\mathbf{L} \cap \mathbf{B} = \{0\}$，但不存在任何过 0 且分离 $\mathbf{L}$ 与 $\mathbf{B}$ 的闭超平面（尽管存在 $\mathbf{B}$ 在 0 处的闭支撑超平面）。

## 解答

**a)** 按有限截断和坐标极限，$A$ 恰为 $\{\sum\xi_n e_n:\sum n|\xi_n|\le1\}$。尾部 Hilbert 范数至多 $1/(N+1)$，故该闭集全有界而紧。若过零超平面支撑 $A$，其线性型因 $A$ 对称必在 $A$ 上恒零，由其张成稠密只可能零型。取 $v=\sum n^{-2}e_n$，有 $\sum n|v_n|=\infty$，故 $\mathbf Rv\cap A=0$。

**b)** $B$ 为紧集 $\{te_0+(1-t)a:0\le t\le1,\ a\in A\}$。取以零为中点、方向 $e_0+v$ 的非退化闭段 $L$。负系数点的 $e_0$ 分量为负；正系数点若属于 $B$ 就会要求 $v$ 的非零倍数属于 $A$（系数为 $1$ 时仍不可能），故交为零。任何在零支撑 $B$ 的连续线性型在 $A$ 上恒零，故在 $E$ 上恒零；其超平面只能是 $E$，这确实支撑 $B$。但 $L$ 横跨两侧，不能分离。

---
