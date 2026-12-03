## 题面

(a) 设 A 为一个集合，且设 $(\mathbf{X}_{i})_{1\leqslant i\leqslant m},(\mathbf{Y}_{j})_{m+1\leqslant j\leqslant m+n}$ 是 A 的子集的两个有限族。设 h 为满足以下条件的最小整数：对每个整数 $r\leqslant m-h$ 以及每个子集 $\{i_{1},\ldots,i_{r+h}\}$ （$r+h$ 个元素，取自 [1, m]），存在一个子集 $\{j_{1},\ldots,j_{r}\}$ ，它由 $[m+1,m+n]$ 中的r个元素组成，使得诸集合 $X_{i_{\alpha}}(1\leqslant\alpha\leqslant r+h)$ 的并集与每一个集合 $Y_{j_{3}}(1\leqslant\beta\leqslant r)$ 相交（这意味着 $m\leqslant n+h$ ). 证明存在 A 的一个有限子集 B，其元素个数至多为 $n+h$ 个，使得每个 $X_{i}(1\leqslant i\leqslant m)$ 以及每一个 $Y_{j}(m+1\leqslant j\leqslant m+n)$ 都与 B 相交。（考虑区间 $[1,m+n]$ 上的序关系，其图形是对角线与由点对 $(i,j)$ （使得 $1\leqslant i\leqslant m$ 、 $m+1\leqslant j\leqslant m+n$ 且 $X_{i}\cap Y_{j}\neq\varnothing$ ）所组成的集合的并集，并将习题5应用于这个有序集。）

(b) 让 $\mathbf{E}$ 和 $\mathbf{F}$ 是两个有限集，且设 $x \to \mathbf{A}(x)$ 为从 $\mathbf{E}$ 到 $\mathfrak{P}(\mathbf{F})$ 中的一个映射。则存在一个单射 $f$ （从 $\mathbf{E}$ 到 $\mathbf{F}$ 中），使得 $f(x) \in \mathbf{A}(x)$ （对每一个 $x \in \mathbf{E}$ ），当且仅当对 $\mathbf{E}$ 的每个子集 $\mathbf{H}$ 我们拥有 $\operatorname{Card}\left(\bigcup_{x \in \mathbf{H}} \mathbf{A}(x)\right) \geqslant \operatorname{Card}(\mathbf{H})$ （证明方法类似于（a）的证明，其中 $h = 0$ ).

(c) 在(b)的假设下，设 $\mathbf{G}$ 为 $\mathbf{F}$ 的一个子集。则存在一个单射 $f$ （从 $\mathbf{E}$ 到 $\mathbf{F}$ 中），使得 $f(x) \in \mathbf{A}(x)$ （对每一个 $x \in \mathbf{E}$ ），并且使得 $f(\mathbf{E}) \supset \mathbf{G}$ ，当且仅当 $f$ 满足(b)的条件，并且对每个子集 $\mathbf{L}$ （$\mathbf{G}$ 的子集），所有 $x \in \mathbf{E}$ （满足 $\mathbf{A}(x) \cap \mathbf{L} \neq \emptyset$ ）所组成的集合的基数是 $\geqslant \operatorname{Card}(\mathbf{L})$ 。（令 $(a_i)_{1 \leqslant i \leqslant p}$ 为 $\mathbf{G}$ 的不同元素的序列，按某种顺序排列；令 $(b_j)_{p+1 \leqslant j \leqslant p+m}$ 为 $\mathbf{F}$ 的不同元素的序列，按某种顺序排列；并令

$$
\left(c _ {k}\right) _ {p + m + 1 \leqslant k \leqslant p + m + n}
$$

为E的不同元素的序列，按某种顺序排列。考虑集合 $[1, p + m + n]$ 上的序关系，其图形是对角线与由满足以下条件的点对 $(i, j)$ 所组成的集合的并集：要么

$$
1 \leqslant i \leqslant p \quad \text { 且 } \quad p + 1 \leqslant j \leqslant p + m \quad \text { 且 } \quad a _ {i} = b _ {j},
$$

$$
\text { 或 } \quad 1 \leqslant i \leqslant p \quad \text { 且 } \quad p + m + 1 \leqslant j \leqslant p + m + n \quad \text { 且 } \quad a _ {i} \in A (c _ {j}),
$$

要么 $p + 1 \leqslant i \leqslant p + m$ 且 $p + m + 1 \leqslant j \leqslant p + m + n$ 且 $b_i \in \mathrm{A}(c_j)$ ;

然后应用练习5。）

## 解答

---
