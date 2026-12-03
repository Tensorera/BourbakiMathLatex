## 题面

**第 16 题**

设 $(W,S)$ 为 Coxeter 系统。对 $s \in S$，以 $W^{(s)}$ 表示 W 的子群 $W_{S-\{s\}}$，以 A 表示形如 $wW^{(s)}$（其中 $w \in W$ 且 $s \in S$）的 W 的子集所成的集合，并以 C 表示形如 $C_w = \{wW^{(s)} \mid s \in S\}$（其中 $w \in W$）的 A 的子集所成的集合；我们称这些子集为 A 的室（习题 15）。

**a)** 证明映射 $w \mapsto \mathbf{C}_w$ 是从 W 到 $\mathfrak{C}$ 的双射。

**b)** 证明两个不同的室 $C_{w}$ 与 $C_{w'}$ 相邻，当且仅当存在 $s \in S$ 使得 $w' = ws$。推出 A（连同 C）是一个公寓（习题 15），我们称其为 (W, S) 的公寓。证明端点为 $C_{w}$ 与 $C_{w'}$ 的最短廊的长度等于 $l_{S}(w^{-1}w')$。

**c)** 令 $\mathfrak{F}$ 为 A 的面的集合，并令 $F \in \mathfrak{F}$。证明存在 S 的唯一子集 X 和 W 的一个元素 $w \in W$，使得 $wW_X = \bigcap_{i \in F} i$。于是称 F 为 X 型。证明 F 的余维等于 X 的基数。证明映射 $j: F \mapsto \bigcap_{i \in F} i$ 是从 $\mathfrak{F}$ 到形如 $wW_X$（其中 $w \in W$、$X \subset S$）的 W 的子集的严格递减双射（关于包含关系）。证明：对满足 $X \subset Y \subset S$ 的每个 Y，每个 X 型面都包含唯一的 Y 型面。

**d)** 令 W 通过左平移作用于 A，并置 $C = C_{e}$。证明 W 在 C 上单纯传递地作用 $^{8}$。令 $C_{1}, \ldots, C_{n}$ 为 A 的室。证明以下条件等价：

**(i)** 序列 $\Gamma = (\mathrm{C}_0 = \mathrm{C},\mathrm{C}_1,\dots ,\mathrm{C}_n)$ 是一个单射廊；

**(ii)** 存在由 S 的元素组成的序列 $\mathbf{s} = (s_1, \ldots, s_n)$，使得 $\mathrm{C}_j = t_j(\mathrm{C}_{j-1})$ 对 $1 \leqslant j \leqslant n$ 成立，其中 $t_j$ 是第 4 项公式 (11) 中定义的 $\Phi(\mathbf{s})$ 的元素。

证明：若这些条件满足，则序列 s 是唯一的，且 $C_{n} = s_{1} \ldots s_{n}(C)$。证明廊 $\Gamma$ 是最短的，当且仅当序列 $\mathbf{s}(\Gamma) = \mathbf{s}$ 是 $w = s_{1} \ldots s_{n}$ 的一个约化分解。

**e)** 令 T 为 S 的共轭元的并集。对 $t \in T$，A 中在 t 下不变的点集 $L_{t}$ 称为 t 所定义的墙。证明 $L_{t}$ 是面板的并集，并且面板 F 包含于 $L_{t}$ 当且仅当 $j(\mathrm{F})$ 形如 $wW_{\{s\}}$，其中 $t = wsw^{-1}$。推出：对任意面板 F，存在唯一的元素 $t = t(\mathrm{F}) \in \mathrm{T}$ 使得 $F \subset L_{t}: L_{t}$ 称为 F 的支撑墙。

证明：若 $w(\mathrm{L}_t) = \mathrm{L}_t$（其中 $w \in \mathrm{W}$），则 $w = 1$ 或 $w = t$。

$f)$ 令 $w', w'' \in W$。置 $C' = w'(C), C'' = w''(C)$，并令 $\Gamma = (C_0 = C', C_1, \ldots, C_n = C'')$ 为端点为 $C'$ 和 $C''$ 的单射廊。令 $t_j$ 为 $T$ 中定义面板 $C_j \cap C_{j-1}$ 的支撑墙的元素（当 $1 \leqslant j \leqslant n$ 时）。证明序列 $\Psi(T) = (w'^{-1} t_j w')_{1 \leqslant j \leqslant n}$ 与序列 $\Phi(s(w'^{-1}(\Gamma))$ 重合。对 $t \in T$，令 $n(\Gamma, t)$ 为 $w'^{-1} tw'$ 在 $\Psi(\Gamma)$ 中出现的次数。由第 4 项引理 1 推出，数 $(-1)^{n(\Gamma, t)}$ 只依赖于 $C'$ 和 $C''$，而不依赖于 $\Gamma$：记其为 $\eta(C', C'', t)$。证明关系 $\eta(C', C'', t) = 1$ 是 $C'$ 与 $C''$ 之间的一个等价关系，并且有两个被 $t$ 置换的等价类。以 $\mathfrak{C}^+(t)$ 表示包含 $C$ 的等价类，以 $\mathfrak{C}^-(t)$ 表示另一个等价类。

证明：对 $w \in \mathbf{W}$ 和 $s \in S$，室 $w(\mathbf{C})$ 属于 $\mathfrak{C}^+(s)$，当且仅当 $l(sw) > l(w)$。

$g)$ 令 $\mathrm{A}^{+}(t)$（分别为 $\mathrm{A}^{-}(t)$）为属于 $\mathfrak{C}^{+}(t)$（分别为 $\mathfrak{C}^{-}(t)$）的室的并集（其中 $t \in \mathrm{T}$）。证明 $\mathrm{A}^{+}(t) \cap \mathrm{A}^{-}(t) = \mathrm{L}_{t}$。（为证明 $\mathrm{A}^{+}(t) \cap \mathrm{A}^{-}(t) \subset \mathrm{L}_{t}$，归结到 $t \in \mathrm{S}$ 的情形。若 $a \in \mathrm{A}^{+}(t) \cap \mathrm{A}^{-}(t)$，置 $a = w\mathrm{W}^{(s)}$，其中 $s \in \mathrm{S}$，且 $w$ 是 $(\varnothing, \mathrm{S} - \{s\})$-约化的（习题 3）。若 $w(\mathrm{C}) \in \mathfrak{C}^{-}(t)$，则 $l(tw) < l(w)$，且 $w = ts_{1}, \ldots, s_{q}$，其中 $s_{j} \in \mathrm{S}$ 且 $l(w) = q + 1$。由于 $a \in \mathrm{A}^{-}(t)$，存在 $x \in \mathrm{W}^{(s)}$，使得 $wx(\mathrm{C}) \in \mathfrak{C}^{+}(t)$。于是

$$
l (t w x) = 1 + l (w x) = 1 + l (w) + l (x),
$$

但由于 $twx = s_1 \ldots s_q x$，这是矛盾。因此，$w(\mathbf{C}) \in \mathfrak{C}^+(t)$ 且 $l(tw) = 1 + l(w)$。若 $x \in \mathrm{W}^{(s)}$ 满足 $l(twx) < l(wx)$，则由习题 1 推出 $twx = wx'$，其中 $x' \in \mathrm{W}^{(s)}$，从而 $ta = a$ 且 $a \in \mathrm{L}_t$。

子集 $\mathbf{A}^{+}(t)$ 和 $\mathbf{A}^{-}(t)$ 称为由墙 $L_{t}$ 确定的 A 的两个半部。若 A 的两个点属于（分别不同时属于）两个半部之一，则称它们位于 $L_{t}$ 的同侧（分别严格位于两侧）。任一面都包含于由 $L_{t}$ 确定的某个半部中。若两个面包含于不同的半部中，则称它们位于 $L_{t}$ 的两侧，或称被 $L_{t}$ 分隔。

$h$）令 $w \in \mathbf{W}$。证明 $l(w)$ 等于分隔 $\mathbf{C}$ 与 $w(\mathbf{C})$ 的墙的数目。

**i)** 证明映射 $\varphi$ 将半部 $A^{+}(t)$（分别将 $A^{-}(t)$）映到 $(1,t)$（分别映到 $(-1,t)$），是从半部集合 $\mathfrak{M}$ 的 $A$ 到集合 $R = \{1, - 1\} \times T$ 的双射（参见第 4 项）。沿用第 4 项引理 1 的记号，证明 $\varphi(w(M)) = U_w(\varphi(M))$ 对所有 $w\in W$ 和 $M\in \mathfrak{M}$ 成立。

## 解答

---
