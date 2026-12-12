## 题面

**第 21 题** ¶

设 A 是一个环，n 是一个 ≥0 的整数。

**(a)** 证明使得 $F^{n}$ 同构于 $A^{n}$ 的 A-模 F 都是秩为 1 的投射模，并且它们在 $P(A)$ 中的类组成一个子群 $P_{n}(A)$ ，其每个元素都被 n 零化。（为证明第一个断言，利用 §2 第 2 节的

命题 5；为证明第二个断言，注意 $\bigwedge^{n} \mathbf{F}^{n}$ 与 $\otimes \mathbf{F}$ 是典范同构的。）

**(b)** 设 $\operatorname{Aut}_n(A)$ 是矩阵 A-代数 $\mathbf{M}_n(A)$ 的自同构组成的群，$\operatorname{Int}_n(A)$ 是 $\mathbf{M}_n(A)$ 的内自同构组成的子群。证明商群 $\operatorname{Aut}_n(A)/\operatorname{Int}_n(A)$ 同构于 $P_n(A)$ （取 $P = P' = A^n$ 应用习题 20，或应用《代数》第 VIII 章 § 1 习题 9）。由此推出：若 $A$ 是一个半局部环或主理想整环，则

$$
\operatorname{Aut} _ {n} (\mathbf {A}) = \operatorname{Int} _ {n} (\mathbf {A}).
$$

\* (c) 若 A 是一个 Dedekind 整环，证明 $P_{n}(A)$ 与 $P(A)$ 的由被 $n_*$ 零化的元素组成的子群相同

## 解答

本题的矩阵阶数须取 $n\ge1$；若 $n=0$，$F^{\oplus0}=A^{\oplus0}=0$ 对任意 $F$ 成立，不能推出秩一。

**(a)** 若 $F^{\oplus n}\simeq A^n$，$F$ 是其中一个直因子，故有限投射。局部化比较秩得到各处秩为 $1$。对两个满足条件的秩一模 $L,L'$，有 $(L\otimes L')^{\oplus n}\simeq L^{\oplus n}\otimes L'\simeq (L')^{\oplus n}\simeq A^n$；取对偶也保条件，故类构成子群。再取最高外幂，$\bigwedge^n(L^{\oplus n})\simeq L^{\otimes n}\simeq A$，故被 $n$ 湮灭。

**(b)** 置 $P=A^n$。每个 $L$ 的类及同构 $\psi:P\to P\otimes L$ 定义矩阵代数自同构 $u\mapsto\psi^{-1}(u\otimes1)\psi$。由第 17 题 (c)，$u\mapsto u\otimes1$ 是 End 同构，因此所得确为自同构。换 $\psi$ 只差内共轭，换同构的 $L$ 不改变外类。若再用 $L'$，按张量结合将对应的两个 $\psi$ 复合，所得外类对应 $L\otimes L'$，所以给群同态 $P_n(A)\to\operatorname{Aut}_n(A)/\operatorname{Int}_n(A)$。第 20 题给满射。若所得自同构为内共轭，则以它扭转 $P$ 的矩阵代数作用后仍同构于原模，第 18 题给对应的 $L$ 为 $\operatorname{End}_{\mathbf M_n(A)}(P)=A$（亦可由矩阵单位直接算出），故核平凡。

若 $A$ 半局部，秩一投射模在有限个剩余域上各取一个基，用中国剩余定理同时提升为一个向量。它在各极大理想处生成，由局部判准全局生成，且从 $A$ 的相应满射局部同秩故是同构。因此 $P(A)$ 平凡。主理想整环上有限生成投射模自由，也给同一结论。

**(c)** 对 Dedekind 整环，Steinitz 分类给秩 $n$ 的有限投射模同构于 $A^{n-1}\oplus\bigwedge^n P$。将它用于 $L^{\oplus n}$，其最高外幂为 $L^{\otimes n}$。因此 $L^{\oplus n}$ 自由恰在 $L^{\otimes n}$ 平凡时成立，即 $P_n(A)$ 恰为 $P(A)$ 的 $n$-挠子群。

---
