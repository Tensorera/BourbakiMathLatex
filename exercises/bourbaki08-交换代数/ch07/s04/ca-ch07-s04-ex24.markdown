## 题面

**第 24 题**

设 A 为整闭 Noether 整环。格 M（关于 A 的）是自反的，其充分必要条件是它满足下列条件：对 A 中元素的每个有序对 $(a, b)$，若 $a \neq 0$ 且 A/aA 上比率为 b 的位似是单射，则 M/aM 上比率为 b 的位似也是单射。（为看条件必要，考虑 M 中满足 $ax + by = 0$ 的两个元素 x、y，并证明对所有 $p \in P(A)$ 有 $y \in aM_{p}$。为证条件充分，利用定理 2 的判别法 (c)，并注意（利用 § 1 第 4 节命题 8）假设可以写成

$$
\operatorname{Ass} (\mathbf {M} / a \mathbf {M}) = \operatorname{Ass} (\mathbf {A} / a \mathbf {A})
$$

对 $a \neq 0$（$\mathbf{A}$ 中）成立，且对每个模 $\mathbf{E}$（满足 $\mathbf{M} \subset \mathbf{E} \subset \mathbf{V}$），存在 $a \neq 0$（在 $\mathbf{A}$ 中）使 $a\mathbf{M} \subset a\mathbf{E} \subset \mathbf{M}$。

## 解答

若 $M$ 自反，设 $by\in aM$，其中 $y\in M$。题设 $b:A/aA\to A/aA$ 单射，局部化仍单射。于每个高度一 $\mathfrak p$，$M_{\mathfrak p}$ 是自由模，故 $b$ 在 $M_{\mathfrak p}/aM_{\mathfrak p}$ 上也单射。因此 $y/a\in M_{\mathfrak p}$ 对所有这样的 $\mathfrak p$ 成立。自反性给出 $y/a\in M$，即 $y\in aM$。

反之假设题中单射性质。取 $z\in\bigcap_{\operatorname{ht}\mathfrak p=1}M_{\mathfrak p}$，选 $0\ne a\in A$ 使 $x=az\in M$，考虑
$$
I=\{b\in A:bx\in aM\}.
$$
对每个高度一 $\mathfrak p$，由 $z\in M_{\mathfrak p}$ 得到某个 $s\notin\mathfrak p$ 使 $sz\in M$，因此 $I\not\subseteq\mathfrak p$。$A$ 正规且 Noether，$A/aA$ 的伴随素理想全为高度一，且数量有限（§1 第 4 段命题 8）。由有限素理想回避，可选 $b\in I$ 不在任何这些伴随素理想中，故它在 $A/aA$ 上作用单射。应用题设知 $x\in aM$，故 $z\in M$。所以 $M$ 等于其高度一局部格之交，也就是自反。

---
