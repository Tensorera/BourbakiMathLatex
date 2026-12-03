## 题面

¶ (a) 设 M, N, M', N' 是模 E 的四个子模，使得 M ∩ N = M' ∩ N' = P。证明

$$
\mathbf {M} = (\mathbf {M} + (\mathbf {N} \cap \mathbf {M} ^ {\prime})) \cap (\mathbf {M} + (\mathbf {N} \cap \mathbf {N} ^ {\prime})).
$$

由此推出，如果 $\mathbf{M}$ 在 $\mathbf{E}$ 中不可约，则必然有 $\mathbf{P} = \mathbf{M}' \cap \mathbf{N}$ 或 $\mathbf{P} = \mathbf{N}' \cap \mathbf{N}$ 。

(b) 设 $(\mathrm{N}_{i})_{1\leqslant i\leqslant n}$ 是 E 中不可约子模的有限族，M 为其交集。证明若 $(\mathrm{P}_{j})_{1\leqslant j\leqslant m}$ 是 E 的子模的有限族，使得 $M=\bigcap_{j}P_{j}$ ，那么对于每个满足 $1\leqslant i\leqslant n$ 的指标 i，存在一个指标 $\phi(i)$ ，使得 $1\leqslant\phi(i)\leqslant m$ ，并且使得，如果我们写 $N_{i}^{\prime}=\bigcap_{k\neq i}N_{k}$ ，则 $M=P_{\phi(i)}\cap N_{i}^{\prime}$ （利用 (a)）。由此推出，如果没有哪个 $P_{j}$ 包含诸 $P_{k}$ （下标 $\neq j$ 者）的交集，则 $m\leqslant n$ （依次将 $N_{i}$ 替换为合适的 $P_{j}$ ，利用上述结果）。由此得出结论：M 在 E 中的两个既约不可约分解，若其中一个是有限的，则它们必然具有相同的项数（参见习题 23）。

## 解答

**(a)** 若 $P=M\cap N\subseteq X,Y\subseteq N$，则 $(M+X)\cap(M+Y)=M+(X\cap Y)$。因为 $m+x=m'+y$ 蕴含 $x-y\in M\cap N\subseteq Y$，故 $x\in X\cap Y$。取 $X=N\cap M'$、$Y=N\cap N'$，两者交为 $P$，即得题式。若 $M$ 不可约，两和之一等于 $M$，其与 $N$ 之交便是 $P$，给出所求。

**(b)** 令 $X_j=N_i'\cap P_j$。其交为 $M$，各自都含 $N_i\cap N_i'=M$。经有限归纳应用上述恒等式，得 $\bigcap_j(N_i+X_j)=N_i$。由 $N_i$ 不可约，某个和已等于 $N_i$，即相应的 $X_j=M$。此证明只要求被替换的那一项不可约，故可依次把每个 $N_i$ 换成一个 $P_j$，始终保持总交为 $M$。由既约性每个 $P_j$ 都必须选到，故 $m\le n$。两有限不可约既约分解交换角色便同长。

如果另一分解有多于 $n$ 项，把全部指标分为 $n+1$ 个非空块，每块取交。每块仍不可删除，因为任选其中一个原指标，其既约性的见证属于所有其他块的交却不属于该块。这样便得到一个不可能的 $n+1$ 项有限既约分解。因此另一分解也有限。

---
