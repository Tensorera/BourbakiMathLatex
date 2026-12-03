## 题面

¶ 设 G 为一个群，S 为 G 的有限对称子集且生成 G。令 $\mathfrak{T}$ 表示 G 的有限子集全体，按包含关系排序；它是一个有向集。

(a) 设 $\mathbf{T} \in \mathfrak{T}$ ，并设 $\mathbf{B}_{\mathbf{T}}$ 为 $\mathbf{G} - \mathbf{T}$ 的连通 S-分量组成的集合（参见习题 18）；设 $\mathbf{B}_{\mathbf{T}}^{\infty} = \mathbf{B}_{\mathbf{T}} - (\mathfrak{T} \cap \mathbf{B}_{\mathbf{T}})$ 。证明 $\mathbf{B}_{\mathbf{T}}$ 是有限的（注意，若 $\mathbf{T} \neq \varnothing$ 且 $\mathbf{Z} \in \mathbf{B}_{\mathbf{T}}$ ，则存在 $t \in \mathbf{T}$ 与 $z \in \mathbf{Z}$ ，它们是 S-相邻的）。

(b) 设 $\mathbf{T}, \mathbf{T}' \in \mathfrak{T}$ 满足 $\mathbf{T} \subset \mathbf{T}'$ 。若 $Z' \in \mathbf{B}_{\mathbf{T}'}$ ，证明存在唯一的元素 $Z \in \mathbf{B}_{\mathbf{T}}$ 使得 $Z' \subset Z$ ；映射 $f_{\mathbf{T}\mathbf{T}'}: \mathbf{B}_{\mathbf{T}'} \to \mathbf{B}_{\mathbf{T}}$ （满足 $f_{\mathbf{T}\mathbf{T}'}(\mathbf{Z}') = \mathbf{Z}$）把 $\mathbf{B}_{\mathbf{T}}^{\infty}$ 映到 $\mathbf{B}_{\mathbf{T}}^{\infty}$ 上。诸 $\mathbf{B}_{\mathbf{T}}$ （其中 $\mathbf{T}$ 遍历 $\mathfrak{T}$）的逆向极限记作 $\mathbf{B}$ 。证明 $B = \varprojlim B_{\mathbf{T}}^{\infty}$ ，且 $B$ 在 $B_{\mathbf{T}}$ 中的像是 $B_{\mathbf{T}}^{\infty}$ 。集合 $B$ 称为 $G$ 的端集；它非空当且仅当 $G$ 是无限的。

(c) 设 $\mathbf{T}$ 为 $\mathbf{G}$ 的一个非空 S-连通有限子集，并设 $\mathbf{Z} \in \mathbf{B}_{\mathbf{T}}^{\infty}$ 。证明存在 $g \in \mathbf{G}$ ，使得 $g\mathbf{T} \cap \mathbf{T} = \varnothing$ 且 $g\mathbf{T} \cap \mathbf{Z} \neq \varnothing$ ，而此时 $g\mathbf{T} \subset \mathbf{Z}$ 。证明存在 $\mathbf{Z}_1 \in \mathbf{B}_{\mathbf{T}}$ ，使得 $g\mathbf{Z}_1$ 包含 $\mathbf{T}$ 以及所有的 $\mathbf{Z}' \in \mathbf{B}_{\mathbf{T}}$ （满足 $\mathbf{Z}' \neq \mathbf{Z}$ ）（注意 $\mathbf{T} \cup \bigcup_{\mathbf{Z}' \neq \mathbf{Z}} \mathbf{Z}'$ 是 S-连通的且不与 $g\mathbf{T}$ 相交）；由此推出，若 $\mathbf{Z}' \in \mathbf{B}_{\mathbf{T}}$ 不同于 $\mathbf{Z}_1$ ，则 $g\mathbf{Z}' \subset \mathbf{Z}$ 。证明，记 $\mathbf{T}' = \mathbf{T} \cup g\mathbf{T}$ ，则 $\mathbf{Z}$ 在 $\mathbf{B}_{\mathbf{T}}^{\infty}$ 中的原像至少由 $n - 1$ 个元素组成，其中 $n = \operatorname{Card}(\mathbf{B}_{\mathbf{T}}^{\infty})$ 。

(d) 设 $S'$ 为 $G$ 的一个有限对称子集，它生成 $G$ ，并设 $B'$ 为 $G$ 的、相对于 $S'$ 的端集。定义 $B$ 到 $B'$ 上的一个双射（化归为 $S \subset S'$ 的情形）。于是 $B$ 的基数与 $S$ 的选取无关；它称为 $G$ 的端数。

(e) 利用 (c) 证明，G 的端数等于 0、1、2 或 $2^{\aleph_0}$ 。

(f) 证明 $\mathbf{Z}$ 的端数是 2，而 $\mathbf{Z}^n$ ( $n \geqslant 2$ ) 的端数是 1。

## 解答

把 $S$ 的邻接图看成无向图。它连通、每个顶点的邻点数有限，并且左平移保图。

**(a)** $T=\varnothing$ 时只有一个分量。若 $T\ne\varnothing$，从任一分量 $Z$ 中一点向某个 $t\in T$ 走一条链。在第一次进入 $T$ 之前的那一步给出由 $Z$ 指向 $T$ 的边。连于有限集 $T$ 的边只有有限条，而每条这样的边至多对应一个 $Z$，故 $B_T$ 有限。

**(b)** 若 $T\subseteq T'$，则 $G\setminus T'$ 的任一分量连接的点也在 $G\setminus T$ 中连接，故它位于后者的唯一一个分量内。这给出 $f_{TT'}$，且这些映射满足传递的复合关系。无限分量只能映到无限分量。反过来，对无限的 $Z\in B_T$，去掉有限集 $T'$ 后，它仍有无限多个点，而这些点分布于有限个 $B_{T'}$ 的分量（由 (a)）。至少一个此类分量无限，且包含在 $Z$ 内。所以限制 $f_{TT'}:B_{T'}^\infty\to B_T^\infty$ 满射。

若一个相容族的某个分量 $Z_T$ 有限，取 $T'=T\cup Z_T$，则该族在 $T'$ 对应的分量必须既含于 $Z_T$ 又不与 $Z_T$ 相交，矛盾。因此 $B=\varprojlim B_T^\infty$。$G$ 有限时取 $T=G$，可知端集为空。若 $G$ 无限，每个 $B_T^\infty$ 非空，且 $G$ 可数（由有限集生成）。取一个递增的有限集穷竭列作为共尾指标列。对任一给定的 $T,Z_T\in B_T^\infty$，选穷竭列从包含 $T$ 的有限集开始，依次利用过渡映射的满射性提升 $Z_T$；所得相容族唯一延到全部有限集。故每个投影的像都是 $B_T^\infty$。

**(c)** 固定 $t_0\in T$。使 $gT\cap T\ne\varnothing$ 的 $g$ 都来自有限集 $TT^{-1}$。但 $gt_0$ 可遍历无限集 $Z$，所以能找到 $gt_0\in Z$ 且 $gT$ 与 $T$ 不交的 $g$。因 $gT$ 连通并与 $Z$ 相遇，它全包含在 $Z$ 内。

$T$ 与其补集里除 $Z$ 外的各分量的并是连通的：每个并进来的分量都由 (a) 的论证与 $T$ 邻接。此并集不与 $gT$ 相交，故位于 $G\setminus gT$ 的一个分量 $gZ_1$ 内。其他 $gZ'$ 都只能在 $Z$ 内。对 $T'=T\cup gT$，每个 $Z'\ne Z_1$ 给出的无限 $gZ'$ 已连通，且作为 $G\setminus gT$ 的完整分量，它也是 $G\setminus T'$ 的完整分量。各个 $gZ'$ 彼此不同。若有 $n$ 个无限分量，至多排除其中一个，故 $Z$ 至少有 $n-1$ 个无限分量作为原像。原像这里取在 $B_{T'}^\infty$ 中。

**(d)** 先设 $S\subseteq S'$，用上标标出邻接图。每个 $S$ 分量包含于唯一的 $S'$ 分量，因此逐坐标包含给出 $B^S\to B^{S'}$。另取 $r$ 使每个 $s'\in S'$ 能写成至多 $r$ 个 $S$ 字母。对有限 $T$，令 $T_r$ 是其在 $S$ 图中距离 $\le r$ 的顶点集，仍有限。在 $T_r$ 外的 $S'$ 链可以将每步替换为长度 $\le r$ 的 $S$ 链，替换后的链避开 $T$，因为每一步的起点离 $T$ 的距离大于 $r$。故每个 $S'$ 图在 $T_r$ 外的分量包含于唯一的 $S$ 图在 $T$ 外的分量。对 $S'$ 端的 $T_r$ 分量这样取其包含分量，给出 $S$ 端的 $T$ 分量。它是无限分量，若 $T$ 增大，由 $T_r$ 也增大可知所得分量相容。

两个构造互逆。对 $S$ 端，第二个构造所用的 $S'$ 分量包含原端的 $T_r$ 处 $S$ 分量，从而返回的 $T$ 处 $S$ 分量包含这同一个非空集合，必与原来的 $T$ 分量相同。对 $S'$ 端，所构造的 $T$ 处 $S$ 分量包含原端的 $T_r$ 处 $S'$ 分量，进一步取 $T$ 处的 $S'$ 包含分量，也必回到原来的一支。一般可把两个生成集分别与并集比较，得所求双射。

**(e)** 沿 (b) 的可数共尾链，$B$ 嵌入可数个有限集的乘积，故 $|B|\le2^{\aleph_0}$。若至少有三个端，选有限 $T_0$ 使这三个端的分量两两不同，这是将分别区分每一对的有限集取并即可。用有限条路径连接 $T_0$ 的顶点，可把它扩大为非空有限连通集，三支仍然分开。由 (c)，对它的每个无限分量，存在一个更大的有限截集，使该分量在新截集外至少有两个无限子分量。有限多个分量的这些新截集可以一起取并，再加上穷竭列的下一有限集，并扩大为有限连通集。由 (b) 的满射性，这一扩大不会消灭已得到的分支。重复如此构造一个共尾序列 $T_0\subseteq T_1\subseteq\cdots$，每一级的每个无限分量在下一级都有至少两支。选一支起点并在每一步指定两个不同的后继，任一二进制无穷序列都决定一个相容族，不同序列决定不同族。于是 $|B|\ge2^{\aleph_0}$。合并上界，端数只能是 $0,1,2,2^{\aleph_0}$。

**(f)** 对 $\mathbf Z$ 取 $\{\pm1\}$，沿对称区间的穷竭，每个区间外恰有左右两个无限分量，过渡映射保持两侧，故有两个端。对 $\mathbf Z^n$ 取标准坐标向量及其逆。每个方盒 $[-m,m]^n$ 的外部连通。给定盒外任一点，至少一个坐标 $i$ 的绝对值大于 $m$。保持此坐标不动，把另一坐标 $j$ 逐步调到 $m+1$，始终在盒外；之后保持 $j$，把其余坐标逐步调到 $m+1$。这样得到从任意盒外点到 $(m+1,\ldots,m+1)$ 的盒外路径。故沿这些盒子每级只有一个无限分量，得到一个端。

---
