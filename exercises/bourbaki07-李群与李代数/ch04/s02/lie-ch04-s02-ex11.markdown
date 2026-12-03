## 题面

**第 11 题**

设 $(\mathbf{W},\mathbf{S})$ 为 Coxeter 系统，I 为由 S 编号的建筑（§ 1，习题 20）。若 $\Gamma = (\mathbf{C}_0,\dots ,\mathbf{C}_n)$ 是一个单射廊，则 $\Gamma$ 的类型（记为 $s(\Gamma)$）是 S 的元素组成的序列 $(s_1,\ldots ,s_n)$，满足面板 $\mathbf{C}_{i - 1}\cap \mathbf{C}_i$ 的类型为 $\mathbf{S} - \{s_i\}$（当 $1\leqslant i\leqslant n$ 时）。若习题 10 的条件 (WI 1) 和 (WI 2) 得到满足，则称 I 为一个 $(\mathbf{W},\mathbf{S})$-建筑。

设 I 是一个宽敞的 (W, S)-建筑（参见习题 10 g)），G 是 I 的满足以下条件的允许自同构群：

(G0) 给定包含同一面板的三个不同室 C、C' 和 C”，存在元素 $g \in G$，使得 $g(\mathrm{C}) = \mathrm{C}$ 且 $g(\mathrm{C}') = \mathrm{C}'$。

取 I 的一个室 C，并以 B 表示 C 在 G 中的稳定子群。

**a)** 证明 G 在 I 的室集上传递地作用。

**b)** 设 $C'$ 和 $C''$ 是两个室。证明 $t(\mathrm{C},\mathrm{C}') = t(\mathrm{C},\mathrm{C}'')$，当且仅当存在 $b \in B$ 使得 $\mathrm{C}'' = b(\mathrm{C}')$（若 $t(\mathrm{C},\mathrm{C}') = t(\mathrm{C},\mathrm{C}'') = w$，取 w 的一个约化分解 s，以及类型为 s 的最短廊 $\Gamma'$ 和 $\Gamma''$，端点分别为 C 与 $C'$、C 与 $C''$。利用 $l(w)$ 作归纳，使用 $(\mathrm{G}_{0})$ 和 a)。推出存在双射 $w \mapsto \mathrm{B}(w)$，从 W 到 B\textbackslash G/B。

**c)** 令 F 为 C 的 S- $\{s\}$ 型面。证明 F 在 G 中的稳定子群等于 B $\cup$ B(s)（若 g(F) = F，则 t(C, g(C)) = 1 或 s）。证明 B $\subset$ B(s)B(s)（使用 (G0)）。

**d)** 证明 B 是 G 的 Tits 子群，且 (G,B) 的 Coxeter 系统典范同构于 (W,S)。（令 $w \in W$ 和 $s \in S$ 满足 $l_{\mathbb{S}}(sw) = l_{\mathbb{S}}(w) + 1$。令 $g \in \mathrm{B}(w)$、$u \in \mathrm{B}(s)$；令 $\mathbf{s} = (s_1, \ldots, s_n)$ 为 $w$ 的一个约化分解，$C = C_0, C_1, \ldots, C_n = g(C)$ 为类型为 s 的最短廊，并取 $\bar{s}_i \in \mathrm{B}(s_i)$；证明利用 $(G_0)$，存在 $b_i \in B$，使得 $C_i = b_1 \bar{s}_1 \ldots b_i \bar{s}_i(C)$。置 $C_i' = u(C_{i-1})$，证明廊 $(C, u(C), u(C_1), \ldots, u(C_n))$ 的类型为 $(s, s)$，因而是最短的。推出 $ug \in \mathrm{B}(sw)$ 且 $B(s) B(w) = B(sw)$。若现在 $l(sw) = l(w) - 1$，置 $w' = sw$：于是 $B(s) B(w') = B(w)$，从而

$$
\mathrm{B} (s) \mathrm{B} (w) = \mathrm{B} (s) \mathrm{B} (s) \mathrm{B} \left(w ^ {\prime}\right) \subset \mathrm{B} \left(w ^ {\prime}\right) \cup \left(\mathrm{B} (s) \mathrm{B} \left(w ^ {\prime}\right)\right) = \mathrm{B} (s w) \cup \mathrm{B} (w);
$$

最后，由于 $\mathrm{B} \subset \mathrm{B}(s)\mathrm{B}(s)$，还有 $\mathrm{B}(w') = \mathrm{B}(sw) \subset \mathrm{B}(s)\mathrm{B}(w)$。

**e)** 证明存在从与 (G, B) 相关的建筑（习题 10）到 I 的唯一同构，它与 G 的作用相容，并将典范室 $C_{e}$ 映到 C。

## 解答

---
