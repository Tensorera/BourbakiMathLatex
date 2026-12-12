## 题面

**第 8 题** ¶

给定环 A，若系数属于 A 的多项式 P(X $_{1}$ , …, X $_{n}$ ) 具有形式 X $^{\alpha}$ + ∑ $_{\beta} c_{\beta}$ X $^{\beta}$，则称其为主导的，其中 β < α 属于乘积有序集 N $^{n}$，并且对所有满足 c $_{\beta}$ ≠ 0 的 β 都如此。在环 R 中，若子环 A 对每个主导多项式 P ∈ A[X $_{1}$ , …, X $_{n}$ ]（任意 n）都满足：P(s $_{1}$ , …, s $_{n}$ ) ≠ 0 对所有元素 s $_{i}$ ∈ R − A（1 ≤ i ≤ n），则称 A 为旁赋值的。

**(a)** 证明若 $\mathbf{A}$ 在 $\mathbb{R}$ 中是旁赋值的，则 $\mathbf{S} = \mathbf{R} - \mathbf{A}$ 中两个元素之积属于 $\mathbf{S}$。

**(b)** 设 A 是环 R 的子环，且 S = R - A 中两个元素之积属于 S；令 $p_{0}$ 为 R 和 A 中由 $a \in A$ 组成的素理想，其中 $sa \in A$ 对所有 $s \in S$ 成立（习题 6 (b)）。A 在 R 中为旁赋值的充要条件是 $A/p_{0}$ 在 $R/p_{0}$ 中为旁赋值的。

**(c)** 设 R 是环，$h: \mathbf{R} \to \mathbf{R}'$ 是环同态。若 $\mathbf{A}'$ 是 $\mathbf{R}'$ 的旁赋值子环，$\mathbf{A} = \bar{h}^{-1}(\mathbf{A}')$ 在 R 中旁赋值。由此证明：若 $(\mathbf{A}, p)$ 是 R 中的极大有序对（习题 7），则 A 在 R 中旁赋值（使用 (b) 及习题 7 (d)、(e)）。

**(d)** 设 $\mathbf{R}'$ 为环，$\mathbf{R}$ 为 $\mathbf{R}'$ 的子环。若 $\mathbf{A}$ 是 $\mathbf{R}$ 的旁赋值子环，证明存在旁赋值子环 $\mathbf{A}'$，它属于 $\mathbf{R}'$，使 $\mathbf{A}' \cap \mathbf{R} = \mathbf{A}$。（若 $S = R - A$ 且 $S_0 = S \cup \{1\}$，考察环 $T' = S_0^{-1}R'$ 及典范同态 $h: R' \to T'$。令 $\mathbf{B}$ 为 $T'$ 中由 $h(A) \cup (h(S))^{-1}$ 生成的子环，令 $\mathfrak{b}$ 为 $\mathbf{B}$ 中由 $(h(S))^{-1}$ 生成的理想。证明 $\mathfrak{b} \neq \mathbf{B}$；取极大有序对 $(\mathbf{A}^{\prime \prime}, \mathfrak{p}^{\prime \prime})$，它属于 $\mathbf{T}'$，使 $\mathbf{B} \subset \mathbf{A}''$ 且 $\mathfrak{b} \subset \mathfrak{p}''$，并令 $\mathbf{A}' = \overline{h}^{-1}(\mathbf{A}'')$。

由此证明，若 R 是整环，则 R 的旁赋值子环正好是 R 与其分式域的赋值环的交。

## 解答

**(a)** 若 $s,t\notin A$ 而 $st=a\in A$，则主导多项式 $XY-a$ 在 $(s,t)$ 处为零，矛盾。

**(b)** 若 $A=R$，旁赋值性空真，商的断言同样平凡。否则 $\mathfrak p_0$ 如第 6 题，且 $s\notin A$ 恰当其类不在 $A/\mathfrak p_0$。若 $A$ 旁赋值而商有主导关系，提升其系数和变量得 $P(s_1,\ldots,s_n)=c\in\mathfrak p_0\subseteq A$。减去常数 $c$ 仍为主导多项式，矛盾（若主项是常数，则多项式为 $1$，在真理想商中不可能为零）。反之，任何 $R$ 中的主导关系取商仍是同型主导关系，故商的旁赋值性蕴含原者。

**(c)** 若有 $A=\bar h^{-1}(A')$ 上的主导关系，施加 $h$ 后系数进入 $A'$，各变量值仍在 $A'$ 外，产生矛盾。任一域中的赋值环 $V$ 旁赋值：若各 $s_i\notin V$，其逆元在极大理想中，将假想关系除以首单项式，则余项每个至少含一个 $s_i^{-1}$，全部在极大理想，不能与 $1$ 相消。现在对极大有序对，若 $A\ne R$，用第 7 题 (d)(e) 将商 $A/\mathfrak p_0$ 表为整环 $R/\mathfrak p_0$ 与其分式域中赋值环的交。它由刚证的逆像性质旁赋值，再由 (b) 回到 $A$。若 $A=R$，结论空真。

**(d)** 若 $A=R$，直接取 $A'=R'$。否则用题给 $T',B,\mathfrak b$。若 $1\in\mathfrak b$，可用有限多个 $s_1,\ldots,s_n\in S$ 写成
$$
1=\sum_{\beta\ne0} h(a_\beta)\prod_i h(s_i)^{-\beta_i},
$$
非零指数皆非负。以一个共同分母单项式相乘，得某个主导多项式 $P(s_1,\ldots,s_n)$ 在 $T'$ 为零。因是局部化，存在 $s\in S_0$ 使 $sP(s_1,\ldots,s_n)=0$ 已在 $R'$ 中成立，故在 $R$ 中成立。若 $s=1$，这直接违反旁赋值性；否则用加入一变量的主导多项式 $Y P(X_1,\ldots,X_n)$ 得同样矛盾。故 $\mathfrak b$ 真。

取包含 $\mathfrak b$ 的素理想，再用第 7 题 (a) 延至极大对 $(A'',\mathfrak p'')$。$A'=h^{-1}(A'')$ 由 (c) 旁赋值，且包含 $A$。若 $s\in S$ 落入 $A'$，则 $h(s)\in A''$，而 $h(s)^{-1}\in\mathfrak p''$，迫使 $1\in\mathfrak p''$，矛盾。故 $A'\cap R=A$。最后，若 $R$ 整，对其分式域应用延拓；在域中旁赋值环的补集乘法封闭，故由第 6 题 (e) 是赋值环。反向由 (c) 的逆像性质得到。

---
