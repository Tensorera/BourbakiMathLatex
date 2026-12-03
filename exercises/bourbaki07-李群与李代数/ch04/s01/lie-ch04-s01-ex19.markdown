## 题面

**第 19 题**

设 A 为一个公寓。假设对任意两个不同的相邻室 $C_{1}$ 和 $C_{2}$，A 都存在一个折叠（习题 18）将 $C_{1}$ 映到 $C_{2}$。令 C 为 A 的一个室，$(\mathrm{C}_{i})_{i\in I}$ 为与 C 相邻且异于 C 的室族。以 $s_{i}$ 表示关于面板 $C\cap C_{i}$ 的反射（习题 18 b)）。置 $S=\{s_{i}\mid i\in I\}$，并以 W 表示由 $s_{i}$ 生成的 A 的自同构群。

**a)** 证明：对任意室 $C'$，存在 $w \in W$ 使得 $C' = w(C)$（对 $d(C, C')$ 作归纳）。

**b)** 证明 (W,S) 是一个 Coxeter 系统（对 $i\in I$，置

$$
\mathrm{P} _ {s _ {i}} = \left\{w \in \mathrm{W} \mid w (\mathrm{C}) \subset \pi_ {i} (\mathrm{A}) \right\},
$$

其中 $\pi_{i}$ 是将 $C_{i}$ 映到 C 的折叠，并证明命题 6 的假设得到满足：为证明条件 (C')，注意若 $w \in P_{s_{i}}$ 且 $ws_{j} \notin P_{s_{i}}$，则

$$
w (\mathrm{C}) \cap w s _ {j} (\mathrm{C}) \subset \pi_ {i} (\mathrm{A}) \cap s _ {i} \pi_ {i} (\mathrm{A}).
$$

由于 $w(\mathbf{C})$ 与 $ws_{j}(\mathbf{C})$ 相邻，故有 $s_i = ws_jw^{-1}$（习题 18 b)）。

**c)** 设 F 是室 C 的一个面。证明 F 在 W 中的稳定子群 $W_{F}$ 由 $s_{i} \in S$（满足 $F \subset C \cap C_{i}$）生成（令 $w \in W_{F}$ 满足 $l_{S}(w) > 1$，并令 $i \in I$ 使得 $w = s_{i}w'$，其中 $l(w') = l(w) - 1$；由命题 6，$w' \in P_{s_{i}}$，因而 $w(\mathrm{C}) \subset s_{i}\pi_{i}(\mathrm{A})$，$F \subset \pi_{i}(\mathrm{A}) \cap s_{i}\pi_{i}(\mathrm{A})$，且 $s_{i} \in W_{F}$）。特别地，$w(\mathrm{C}) = \mathrm{C}$，当且仅当 w = 1。

**d)** 证明映射 $a \mapsto W_{\{a\}}$ 是从公寓 A 到与 (W, S) 相关的公寓（习题 16）的同构，并且与 W 的作用相容。

## 解答

---
