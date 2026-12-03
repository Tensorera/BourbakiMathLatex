## 题面

**第 21 题**

设 $(W,S)$ 为 Coxeter 系统，A 为其相关公寓（参见习题 16，沿用其中的记号）。

**a)** 证明 A 存在唯一的编号（称为典范编号），使面 F 的类型正是习题 16 c) 中定义的类型。今后总假定 A 配备此编号。

**b)** 证明 $\mathbf{A}$ 的允许自同构正是 $\mathbf{W}$ 的作用。

**c)** 设 D 是 A 的包含至少一个室的子集。证明以下条件等价：

**(i)** D 是包含 D 的 A 的各半部（习题 16 g)）的交；

**(ii)** D 是凸的；

**(iii)** 每当两个面 $F_{1}$ 和 $F_{2}$ 包含于 D 中时，$F_{1} \cup F_{2}$ 的凸包包含于 D 中；

**(iv)** 每当一个室 $\mathbf{C}_1$ 和一个面 $\mathbf{F}$ 包含于 $\mathrm{D}$ 中，且 $(C_1, \ldots, C_n)$ 是满足 $\mathbf{F} \subset \mathbf{C}_n$ 的最短廊时，有 $C_i \subset D$ 对 $1 \leqslant i \leqslant n$ 成立。

（为证明 (iii) $\Longrightarrow$ (iv)，使用习题 15 $b$）。为证明 (iv) $\Longrightarrow$ (i)，用反证法。令 $D'$ 为包含 D 的 A 的各半部的交；令 $a \in D' - D$，令 $C_0$ 为包含于 D 的一个室，并令 $(C_0, C_1, \ldots, C_n)$ 为满足 $a \in C_n$ 的最短廊。于是 $C_j \subset D'$ 对所有 $j$ 成立。证明存在一个整数 $j$，满足 $0 \leqslant j < n$，使得 $C_j \subset D$ 且 $C_{j+1} \not\subset D$。令 M（分别为 $M'$）为由面板 $C_j \cap C_{j+1}$ 的支撑墙确定且包含 $C_j$（分别包含 $C_{j+1}$）的 A 的半部。证明 D $\not\subset M$。令 $b \in D \cap (A - M)$，并令 $\Gamma = (C_j, C_1', \ldots, C_p')$ 为满足 $b \in C_p'$ 的最短廊。于是 $C_k' \subset D$ 对 $1 \leqslant k \leqslant p$ 成立，且 $C_p' \subset M'$。令 $\pi$ 为像为 $M'$ 的 A 的折叠（习题 18 $c$）：于是 $\pi(C_j) = C_{j+1}$，且廊 $\pi(\Gamma)$ 不是单射的（习题 18 $a$）。若 $\Gamma' = (C_{j+1}, C_2', \ldots, C_{p-2}', C_p')$

是从 $\pi(\Gamma)$ 中删去两个相邻相等室之一所得的廊，则廊 $(\mathrm{C}_{j}, \mathrm{C}_{j+1}, \mathrm{C}_{2}', \ldots, \mathrm{C}_{p-2}', \mathrm{C}_{p}')$ 由 $\Gamma$ 的定义是最短的。由 (iv) 推出 $\mathrm{C}_{j+1} \subset \mathrm{D}$。矛盾。）

## 解答

---
