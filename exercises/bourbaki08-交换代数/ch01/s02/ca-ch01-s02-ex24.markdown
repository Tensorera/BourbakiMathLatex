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

---
