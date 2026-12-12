## 题面

**第 24 题**

右 A-模 M 的子模 $M'$ 称为纯的，如果用 $j: M' \rightarrow M$ 表示典范单射，同态

$$
j \otimes 1 _ {N} \colon M ^ {\prime} \otimes_ {A} N \rightarrow M \otimes_ {A} N
$$

对每个左 A-模 N 是单射。若 $M'$ 是 M 的直因子或 $M/M'$ 平坦，情形就是如此，但这两个条件不是必要的（习题 4）。

**(a)** 证明：为使 $\mathbf{M}'$ 是 $\mathbf{M}$ 的纯子模，必须且只需：若 $(m_i')_{i\in I}$ 是 $\mathbf{M}'$ 的元素的有限族， $(x_j)_{j\in J}$ 是 $\mathbf{M}$ 的元素的族，使 $m_i' = \sum_{j\in J} x_j a_{jl}$ 对所有 $i\in I$ 成立，且 $(a_{jl})$ 是 $\mathbf{A}$ 的元素的族，则存在族 $(x_j')_{j\in J}$ （元素属于 $\mathbf{M}'$ ）使 $m_i' = \sum_{j\in J} x_j' a_{jl}$ 对所有 $i\in I$ 成立。（为看出条件是充分的，利用第 11 目的引理 10 证明 $\mathbf{M}' \otimes_{\mathbf{A}} \mathbf{N} \to \mathbf{M} \otimes_{\mathbf{A}} \mathbf{N}$ 对每个有限生成左 A-模 $\mathbf{N}$ 是单射；为看出条件是必要的，考虑有限生成左 A-模 $\mathbf{N} = \mathbf{L}/\mathbf{R}$ ，其中 $\mathbf{L}$ 是有限生成自由 A-模而 $\mathbf{R}$ 是 $\mathbf{L}$ 的有限生成子模。）由这个判别准则推出：若 $\mathbf{A}$ 是主理想整环，则 A-模的纯子模概念与《代数学》第七章 §2 习题 7 中的概念一致。

**(b)** 设 M 是右 A-模，M' 是 M 的子模，M” 是 M' 的子模。证明：若 M' 是 M 的纯子模且 M” 是 M' 的纯子模，则 M” 是 M 的纯子模且 M'/M” 是 M/M” 的纯子模。若 M” 是 M 的纯子模，则 M” 是 M' 的纯子模。

**(c)** 证明：若 N 与 P 是 M 的两个子模，使 $N \cap P$ 与 $N + P$ 在 M 中是纯的，则 N 与 P 是 M 的纯子模。给出 $Z^{2}$ 的两个子模 N、P 的例子，它们在 $Z^{2}$ 中是纯的，但 $N + P$ 不是 $Z^{2}$ 的纯子模。

**(d)** 设 C 是交换环，E、F 是两个 C-模；证明：若 $E'$ （相应地 $F'$ ）是 E（相应地 F）的纯子模，则典范映射 $E' \otimes_{C} F' \to E \otimes_{C} F$ 是单射，且把 $E' \otimes_{C} F'$ 等同于 $E \otimes_{C} F$ 的一个纯子模。

**(e)** 设 $\rho: \mathbf{A} \to \mathbf{B}$ 是环同态， $\mathbf{M}$ 是右 A-模， $\mathbf{M}'$ 是 $\mathbf{M}$ 的纯子模。证明 $\mathbf{M}_{(\mathbf{B})}' = \mathbf{M}' \otimes_{\mathbf{A}} \mathbf{B}$ 典范地等同于 $\mathbf{M}_{(\mathbf{B})} = \mathbf{M} \otimes_{\mathbf{A}} \mathbf{B}$ 的一个纯子模。

## 解答

**(a)** 将方程中的系数记为 $a_{ji}$，使第 $i$ 条为 $m_i'=\sum_jx_j a_{ji}$。只需有限个未知数，因为每个造出等式的和有限且等式有限多。取有限自由左模 $L$，基为 $e_i$，令 $R$ 由 $r_j=\sum_i a_{ji}e_i$ 生成。向量 $\sum_i m_i'\otimes e_i$ 在 $M\otimes_A(L/R)$ 为零。若 $M'$ 纯，它已在 $M'\otimes_A(L/R)$ 为零，即有 $\sum_i m_i'\otimes e_i=\sum_j x_j'\otimes r_j$，其中 $x_j'\in M'$。比较分量得到所需方程。反之，对于有限表示的左模 $L/R$，任一张量核元素正是上述形式，由方程条件为零。由第 10 题，任意左模是有限表示模的过滤直极限，张量与直极限交换且过滤直极限保单射，故对任意左模仍单射。主理想整环上，每个有限表示模是有限个自由或循环模的直和；测试循环模 $A/\alpha A$ 时，单射恰是 $M'\cap M\alpha=M'\alpha$，即所引旧定义。

**(b)** 第一项由两个张量单射的复合。对任意左模 $N$，写出以 $M',M$ 为中项及同一 $M''$ 为左项的张量右正合列。若 $(M'/M'')\otimes_A N$ 的某元在 $(M/M'')\otimes_A N$ 为零，则其在 $M'\otimes_A N$ 的代表在 $M\otimes_A N$ 中来自 $M''\otimes_A N$；由 $M'\otimes_A N\hookrightarrow M\otimes_A N$，它已在 $M'\otimes_A N$ 来自该左项。故商包含纯。最后，$M''\otimes_A N\to M\otimes_A N$ 单射时，它分解经过 $M'\otimes_A N$，故前半箭头单射。还可由同一图反向看出：若 $M''$ 纯于 $M$ 且 $M'/M''$ 纯于 $M/M''$，则 $M'$ 纯于 $M$。先把在 $M\otimes_A N$ 中为零的元素降到商，再用左项的单射。

**(c)** 写 $J=N\cap P$、$S=N+P$。由 (b)，$J$ 纯于 $S$，且 $S/J=(N/J)\oplus(P/J)$，所以两商因子纯于 $S/J$。用 (b) 的反向事实得 $N,P$ 纯于 $S$，再由 $S$ 纯于 $M$ 得结论。反例取 $N=\mathbb Z(1,0)$、$P=\mathbb Z(1,2)$，各为 $\mathbb Z^2$ 的直因子。但 $N+P=\mathbb Z\oplus 2\mathbb Z$，含 $(0,2)\in 2\mathbb Z^2$，却不含以和中某元素乘 $2$ 得到该元素的解，故不纯。

**(d)** 所给映射分解为 $E'\otimes_C F'\to E\otimes_C F'\to E\otimes_C F$，由两次纯性而单射。再与任意 $C$ 模 $N$ 张量，利用结合律、交换对称性，仍分解成用 $F'\otimes_C N$ 测试 $E'\subset E$，及用 $E\otimes_C N$ 测试 $F'\subset F$ 的两个单射。故其像纯。

**(e)** 取左 $A$ 模 $B$ 测试纯性，先得扩张的典范包含。对任一左 $B$ 模 $N$，$(M'\otimes_A B)\otimes_B N\to(M\otimes_A B)\otimes_B N$ 在自然结合恒等式下等于 $M'\otimes_A N\to M\otimes_A N$，利用限制标量后原纯性即得单射。

---
