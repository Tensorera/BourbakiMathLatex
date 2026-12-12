## 题面

设 X 是拓扑空间，A 是 X 的子空间（不必闭）；记子空间 $(\mathrm{X} \times \{0\}) \cup (\mathrm{A} \times \mathbf{I})$ 为 C，它是 $X \times I$ 的子空间。假设 C 是 $X \times I$ 的收缩核。设 U 是 C 的子集，使得 $\mathrm{U} \cap (\mathrm{X} \times \{0\})$ 和 $\mathrm{U} \cap (\mathrm{A} \times \mathbf{I})$ 分别是 $X \times \{0\}$ 和 $A \times I$ 中的开集。a) 令 $V_{0}$ 为满足 $x \in X$ 且 $(x, 0) \in \mathrm{U}$ 的 x 的集合；对于 $n \geqslant 1$，令 $V_{n}$ 为 X 中所有开集 W 的并，其中 $(\mathrm{W} \cap \mathrm{A}) \times [0, 1/n]$ 包含于 U。

证明 $A \cap V_{0} = \bigcup_{n \geqslant 1} A \cap V_{n}$；还要证明，X 中满足 $W \cap A \subset V_{n}$ 的每个开集 W 都包含于 $V_{n}$。

**b)** 证明 $\mathrm{V} \subset \bigcup_{n \geqslant 1} \mathrm{V}_n$。

**c)** 证明 U 在 C 中是开的。

**d)** 证明对 (X, A) 同伦扩张性质成立。

## 解答

**a)** 对 $a\in A\cap V_0$，$U\cap(A\times I)$ 在 $(a,0)$ 处包含一个相对开矩形，取 $1/n$ 更小便得 $a\in V_n$。反之 $A\cap V_n$ 的各点在高度零处属于 $U$。按定义恰有 $(V_n\cap A)\times[0,1/n]\subset U$，所以若开 $W$ 满足 $W\cap A\subset V_n$，则 $W$ 本身就是定义 $V_n$ 的可用开集，故 $W\subset V_n$。同样的论证适用于原法文中半开的 $[0,1/n[$。

**b)** 题面的 $V$ 应为 $V_0$。写给定收缩为 $r=(r_X,r_I)$。若 $x\in V_0\setminus\bigcup_nV_n$，则 $x\in\overline A$，否则有开邻域不遇 $A$，按 (a) 已落入每个 $V_n$。连续性及 $r_I(a,t)=t$ 对 $a\in A$ 成立，推出 $r_I(x,t)=t$。取充分小的 $t>0$，使 $r_X(x,t)\in V_0$；又由 $r$ 取值于 $C$ 且高度为正，$r_X(x,t)\in A$。从 (a) 得它在某 $V_n$ 中。由连续性取 $x$ 的开邻域 $W$，使 $r_X(W,t)\subset V_n$。对 $a\in W\cap A$ 有 $r_X(a,t)=a$，故 $W\cap A\subset V_n$，由 (a) 得 $x\in V_n$，矛盾。

**c)** 在高度正处由 $A\times I$ 的相对开性判定。在 $(x,0)\in U$，取含 $x$ 的 $V_0\cap V_n$（由 (b)），与高度区间 $[0,1/n[$ 相乘再交 $C$，即为在 $U$ 内的相对开邻域。

**d)** (c) 说明柱的最终拓扑与 $C$ 的子空间拓扑相同。对任意目标，给定的初始映射与 $A$ 上同伦遂能连续粘合于 $C$，再与 $r$ 复合，即得扩张。

---
