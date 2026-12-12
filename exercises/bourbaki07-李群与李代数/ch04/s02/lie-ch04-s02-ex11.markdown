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

中文 (G0) 末式应为 $g(C')=C''$（英文本 p. 50）。即使按原书这一正确转录，局部条件仍不足以推出 b)–e)。

**a)** 对任意相邻的不同室 $D_1,D_2$，同一面板上可取第三室。以第三室为 (G0) 中的固定室，可将 $D_1$ 送到 $D_2$。沿廊得室传递性。若按中文的两个室均固定去读，则条件空泛，连 a) 也会失败。

**b)–e) 的反例。** 取 $G=\mathfrak S_3*_{\mathfrak S_2}\mathfrak S_3$ 的 Bass–Serre 树（顶点为两类因子陪集，边为公共子群的陪集；交替正规形证明无环）。树为三正则，以边为室、着双色的顶点为面板，是无限二面体型建筑。任意两条边的最短廊唯一，类型是唯一的交替约化词，并且所有交替词都可实现，故满足 (WI 1)、(WI 2)。每个顶点稳定子在三个邻边上的作用为 $\mathfrak S_3$ 的自然作用，故 (G0) 成立。但边稳定子 $B$ 只有阶二，而从固定边出发指定某个长度 $r$ 的交替类型时，有 $2^r$ 个不同终室。因此 $r\ge2$ 已否定 b)。更进一步，$B$ 本身也不是 Tits 子群。由于 $|B|=2$，任一双陪集大小只能为 $2$ 或 $4$；能与 $B$ 拼成指数至少为三的群者，必得一个六阶群。树上的有限群固定顶点（可取其有限不变子树的中心，作用不倒转边），故六阶群必为某顶点稳定子。非平凡的 $B$ 在原边的两个端点处都只固定这一条邻边；由固定子树的连通性，它只固定原边及其两端。故唯一两个候选秩一子群是原边的两个端点稳定子。取它们的非平凡双陪集 $C(s),C(t)$，则 $C(s)C(t)$ 可到达四条类型为 $(s,t)$ 的终边，每个 $B$ 轨道至多两条，且均不属于 $C(t)$。这违反习题 3 的条件 (3)，并否定 d)、e)。对于 c)，单纯的局部结论仍成立：$B\cup B(s)$ 是面板稳定子，基点外邻室传递，厚性给 $B\subset B(s)^2$，其中 $B(s)$ 是距离 $s$ 的那一类。

**补足假设后的结论。** 可要求第 10 题的 (G)，并采用 Weyl 距离的通常升阶公理（对结构建筑它由第 13 题的面板最近室论证推出）。对共同约化类型的两最短廊，先用归纳把前缀对齐。最后面板的最近室是倒数第二室；因为允许的类型为升阶，对应前缀是到该面板的最短廊。用 (G) 固定整个前缀并把两个末室互送，得 b)。面板稳定子即 c)。若 $\ell(sw)>\ell(w)$，在 $C$ 到 $ugC$ 的廊中先走 $C\to uC$，再走 $u$ 像廊；类型约化，升阶公理给终点标签 $sw$，故 $B(s)B(w)=B(sw)$。下降情形先用 $w'=sw$ 的升阶式，再用 $B(s)^2=B\cup B(s)$，得所需两类。各相邻室都可用简单双陪集到达，因此生成条件也成立，完成 d)。最后 $G^{(s)}$ 是基室相应顶点的稳定子：其 Weyl 标签恰为 $W_{S\setminus\{s\}}$，因为在该顶点的室集内换室只用其余类型（结构建筑中由公寓或到面的最短廊可见）。故从相关建筑将 $gG^{(s)}$ 映到该基顶点的 $g$ 像即为所求等变编号同构。基室及等变性决定每个顶点，唯一。

---
