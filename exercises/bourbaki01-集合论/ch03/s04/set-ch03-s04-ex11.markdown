## 题面

设A为一个集合，并设R为A的有限子集集合F(A)的一个子集。若R满足以下条件，则称R是可移动的：

（MO）如果 X、Y 是 R 的两个不同元素，并且如果 $z \in X \cap Y$ ，那么存在 $Z \subset X \cap Y$ 属于 R 且满足 $z \notin Z$ .

A 的子集 P 被称为纯的，如果它不包含属于 R 的任何集合。

(a) 证明 $\mathbf{A}$ 的每一个纯子集都包含在 $\mathbf{A}$ 的一个极大纯子集中 .

(b) 设 M 是 A 的一个极大纯子集。证明对每个 $x \in \complement M$ 存在 M 的唯一的有限子集 $\mathbf{E}_{\mathbf{M}}(x)$ ，使得 $\mathbf{E}_{\mathbf{M}}(x) \cup \{x\} \in \Re$ 。此外，如果 $y \in \mathbf{E}_{\mathbf{M}}(x)$ ，集合 $(\mathbf{M} \cup \{x\}) - \{y\}$ 是 A 的一个极大纯子集。

(c) 设M、N是A的两个极大纯子集，使得 $N \cap GM$ 是有限的。证明 Card (M) = Card (N)。（对 $N \cap GM$ 的基数进行归纳证明，利用（b）。）

(d) 设 M, N 为 A 的两个极大纯子集，并令 $N' = N \cap CM$ , $M' = M \cap CN$ . 证明

$$
\mathbf {M} ^ {\prime} \subset \bigcap_ {x \in \mathbb {N} ^ {\prime}} \mathrm{E} _ {\mathbf {M}} (x).
$$

\* 由此推出 $\operatorname{Card}(\mathbf{M}) = \operatorname{Card}(\mathbf{N})$ （根据 (c)，我们可归结为 $\mathbf{N}'$ 和 $\mathbf{M}'$ 为无限的情形；然后证明 $\operatorname{Card}(\mathbf{M}') \leqslant \operatorname{Card}(\mathbf{N}')$ ). *

## 解答

**(a)** 包含给定纯集的纯集之链，其并仍纯，因为有限的禁止集若落入并，已落入链的一项。由 Zorn 引理得极大元。

**(b)** $M\cup\{x\}$ 非纯，故含一个禁止集 $C_x$；它必须含 $x$。若有两个不同的，按 (MO) 用 $z=x$ 会得到一个包含于 $M$ 的禁止集，矛盾。于是 $C_x=E_M(x)\cup\{x\}$ 唯一。删掉 $y\in E_M(x)$ 后得到的 $M_1=(M\cup\{x\})\setminus\{y\}$ 为纯。加回 $y$ 显然不纯。对任何 $z\notin M\cup\{x\}$，它的禁止集 $C_z$ 不含 $y$：否则对 $C_x,C_z$ 应用 (MO) 可产生包含于 $M$ 的禁止集（两者的交不含 $x,z$）。所以 $C_z\subset M_1\cup\{z\}$，证明 $M_1$ 极大。

**(c)** 若 $N\setminus M$ 为空，由极大性 $N=M$。否则取 $x\in N\setminus M$。$C_x$ 不可能包含在 $N$，故可取 $y\in E_M(x)\setminus N$。用 (b) 交换 $y$ 与 $x$ 得极大纯集 $M_1$，与 $M$ 等势，而 $|N\setminus M_1|=|N\setminus M|-1$。对这个有限整数归纳即可。

**(d)** 英文印本第 234 页确为交号，这个包含式不成立。例如禁止集只有 $\{a,b\},\{c,d\}$，它们不交，满足 (MO)。取 $M=\{a,c\}$、$N=\{b,d\}$，则 $E_M(b)=\{a\}$、$E_M(d)=\{c\}$，交为空。正确的包含是 $M'\subseteq\bigcup_{x\in N'}E_M(x)$。

事实上所有包含意义下极小的禁止集两两不交：若两者共有一个点，(MO) 产生真子集中的禁止集，违反极小性。每个禁止集含一个极小禁止集，因为它有限。若有空禁止集则无纯集可论；否则极大纯集必须包含所有不在这些块中的点，并且在每个极小禁止块中恰遗漏一个点。比较 $M,N$，若某块中各自遗漏的点不同，$N'$ 和 $M'$ 在该块中各有一个点 $x$、$y$，且 $E_M(x)$ 为该块除了 $x$ 的部分，故含 $y$。这样既得到修正的并集包含，也在 $N',M'$ 之间给出逐块双射。合并 $M\cap N$ 上的恒等映射即得 $\operatorname{Card}(M)=\operatorname{Card}(N)$，包括星号所问的无限情形。

---
