## 题面

**第 6 题** ¶

设 A 是环，M 是左 A-模。正合序列

$$
\mathrm{L} _ {n} \rightarrow \mathrm{L} _ {n - 1} \rightarrow \dots \rightarrow \mathrm{L} _ {1} \rightarrow \mathrm{L} _ {0} \rightarrow \mathrm{M} \rightarrow 0
$$

其中 $L_{i}$ 是自由左 A-模（ $0 \leqslant i \leqslant n$ ），称为 M 的长度为 n 的表示或 M 的 n-表示。若所有 $L_{i}$ 都是有限生成的自由模，则称该表示为有限表示。

若 M 是有限生成的左 A-模，用 $\lambda(M)$ 表示一个上确界（有限的或 $+\infty$ ），即整数 $n \geqslant 0$ （M 对之有有限 $n$ -表示）的上确界。若 M 不是有限生成的，则置 $\lambda(M) = -1$ 。

**(a)** 设 $0 \to \mathbf{P} \to \mathbf{N} \to \mathbf{M} \to 0$ 是左 A-模的正合序列。则 $\lambda(\mathbf{N}) \geqslant \inf(\lambda(\mathbf{P}), \lambda(\mathbf{M}))$ 。（从两个 $n$ -表示——分别属于 $\mathbf{P}$ 与 $\mathbf{M}$ ——出发，利用 §1 习题 5 为 $\mathbf{N}$ 导出一个表示。）

**(b)** 设 $M_{n} \xrightarrow{u_{n}} M_{n-1} \rightarrow \cdots \rightarrow M_{0} \xrightarrow{u_{0}} M \rightarrow 0$ 是 M 的有限 n-表示；证明：若 $\lambda(M) > n$ ，则 $\operatorname{Ker}(u_{n})$ 是有限生成的 A-模。（设

$$
\mathrm{L} _ {n + 1} \xrightarrow {v _ {n + 1}} \mathrm{L} _ {n} \longrightarrow \dots \longrightarrow \mathrm{L} _ {2} \xrightarrow {v _ {2}} \mathrm{L} _ {1} \xrightarrow {v _ {1}} \mathrm{L} _ {0} \xrightarrow {v _ {0}} \mathrm{M} \longrightarrow 0
$$

是一个有限 $(n + 1)$ -表示——它属于 $\mathbf{M}$ ；令 $\mathbf{P} = \operatorname{Ker}(v_0)$ ，使存在一个 $n$ -表示，属于 $\mathbf{P}$ ：

$$
\mathrm{L} _ {n + 1} \xrightarrow {v _ {n + 1}} \mathrm{L} _ {n} \longrightarrow \dots \longrightarrow \mathrm{L} _ {2} \xrightarrow {v _ {2}} \mathrm{L} _ {1} \xrightarrow {v _ {1}} \mathrm{P} \longrightarrow 0.
$$

把 (a) 的方法应用于正合序列 $0 \rightarrow P \rightarrow L_{0} \rightarrow M \rightarrow 0$ ，得到一个正合序列

$$
\mathrm{M} _ {n} \oplus \mathrm{L} _ {n + 1} \xrightarrow {w _ {n}} \mathrm{M} _ {n - 1} \oplus \mathrm{L} _ {n} \xrightarrow {w _ {n - 1}} \dots \xrightarrow {w _ {1}} \mathrm{M} _ {0} \oplus \mathrm{L} _ {1} \xrightarrow {w _ {0}} \mathrm{L} _ {0} \longrightarrow 0
$$

以及正合序列 $0 \to \operatorname{Ker}(v_{i+1}) \to \operatorname{Ker}(w_i) \to \operatorname{Ker}(u_i) \to 0$ （§1 第 4 目，命题 2）。最后注意 $\operatorname{Ker}(w_i)$ 是 $\mathbf{M}_i \oplus \mathbf{L}_{i+1}$ 的直因子。

**(c)** 证明在 (a) 的假设下

$$
\lambda (\mathbf {M}) \geqslant \inf (\lambda (\mathbf {N}), \lambda (\mathbf {P}) + 1).
$$

（若 $n \leqslant \inf(\lambda(N), \lambda(P) + 1)$ ，则对 $n$ 用归纳法并如 (a) 中那样论证且利用 (b)，证明 $\lambda(M) \geqslant n$ 。）

**(d)** 证明在 (a) 的假设下

$$
\lambda (\mathrm{P}) \geqslant \inf (\lambda (\mathrm{N}), \lambda (\mathrm{M}) - 1).
$$

（与 (c) 中方法相同。）由此推出：若 $\lambda(N) = +\infty$ ，则 $\lambda(M) = \lambda(P) + 1$ 。

**(e)** 由 (a)、(c) 与 (d) 推出：若 $\mathbf{N} = \mathbf{M} \oplus \mathbf{P}$ ，则

$$
\lambda (\mathbf {N}) = \inf (\lambda (\mathbf {M}), \lambda (\mathbf {P})).
$$

特别地，为使 N 有有限表示，必须且只需 M 与 P 也都有有限表示。

**(f)** 设 $N_{1}$ 、 $N_{2}$ 是 A-模 M 的两个子模。假设 $N_{1}$ 与 $N_{2}$ 都有有限表示。为使 $N_{1} + N_{2}$ 有有限表示，必须且只需 $N_{1} \cap N_{2}$ 是有限生成的。

## 解答

记 $\mathrm{FP}_n$ 为存在有限 $n$-表示。为便于归纳，$\mathrm{FP}_{-1}$ 不加条件。有限自由覆盖指从有限生成自由模出发的满射。

**(a)** 在短正合列中，从 $P,M$ 各自的有限自由覆盖出发，对 $M$ 的覆盖提升到 $N$，将两覆盖取直和得到 $N$ 的覆盖（§1 第 5 题）。所产生的三核仍构成短正合列：把 $N$ 的核向 $M$ 的核投影，给定 $M$ 的核元素，先提升后再借 $P$ 的覆盖消去它在 $N$ 中的像；其余正合直接检验。逐级在三核上重复，得到合适长度的有限表示。

**(b)** 一步 Schanuel 引理如下：若两个自由模 $F,F'$ 分别满射到同一模，核为 $K,K'$，则纤维积沿两个投影都分裂，给出 $K\oplus F'\simeq K'\oplus F$。对两个给定有限表示的各级核迭代应用：若上一级两核在各添一个有限自由模后同构，则把该有限自由模通过恒等映射加到相应下一级的满射，再应用一步引理。因而各级的两核在添有限自由模后同构。比较题中 $M_i$ 的表示与任一有限 $(n+1)$-表示，后者第 $n$ 级核是下一项的像，有限生成；所求第 $n$ 级核也因稳定同构而有限生成。特别地，若 $Q$ 有 $\mathrm{FP}_n$（$n\ge1$），其**任一**有限自由覆盖的核有 $\mathrm{FP}_{n-1}$：对固定的第零级覆盖，连续由 (b) 给各级有限生成的核选有限自由覆盖，直至第 $n$ 级。反向直接把表示接在该覆盖上。

**(c)** 对 $n\ge0$ 证明：$N$ 有 $\mathrm{FP}_n$ 且 $P$ 有 $\mathrm{FP}_{n-1}$ 蕴含 $M$ 有 $\mathrm{FP}_n$。$n=0$ 只用满射 $N\to M$。对 $n\ge1$，在 (a) 的兼容有限自由覆盖中，$K_N$ 有 $\mathrm{FP}_{n-1}$，$K_P$ 有 $\mathrm{FP}_{n-2}$（$n=1$ 时后者无条件）。归纳给出 $K_M$ 有 $\mathrm{FP}_{n-1}$，接上 $M$ 的覆盖。

**(d)** 类似证明：$N$ 有 $\mathrm{FP}_n$ 且 $M$ 有 $\mathrm{FP}_{n+1}$ 蕴含 $P$ 有 $\mathrm{FP}_n$。$n=0$ 时取任一有限自由模满射到 $N$；它到 $M$ 的复合之核有限生成，由 (b) 的 $n=0$ 情形，且此核满射到 $P$。对 $n\ge1$ 已知 $P$ 有限生成，故给三模选 (a) 的兼容覆盖。在核短正合列中，$K_N$ 有 $\mathrm{FP}_{n-1}$、$K_M$ 有 $\mathrm{FP}_n$，由归纳 $K_P$ 有 $\mathrm{FP}_{n-1}$。这得到不等式。当 $\lambda(N)=+\infty$，(c) 给 $\lambda(M)\ge\lambda(P)+1$；若 $\lambda(M)$ 有限，(d) 给反向不等式，若为无穷，(d) 迫使 $\lambda(P)=+\infty$。

**(e)** 一向由 (a)。直和有 $\mathrm{FP}_0$ 时，两因子作为其商有 $\mathrm{FP}_0$。若直和有 $\mathrm{FP}_n$（$n\ge1$），选两因子的有限自由覆盖，直和覆盖之核为各核的直和，由 (b) 有 $\mathrm{FP}_{n-1}$。对直和的级数归纳给每个核的 $\mathrm{FP}_{n-1}$，从而每个原因子有 $\mathrm{FP}_n$。于是得到等式。

**(f)** 用 $0\to N_1\cap N_2\to N_1\oplus N_2\to N_1+N_2\to0$。中项有 $\mathrm{FP}_1$；由 (c) 与 (d) 分别得到题中两向蕴含。

---
