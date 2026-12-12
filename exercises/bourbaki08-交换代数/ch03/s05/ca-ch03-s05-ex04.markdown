## 题面

**第 4 题** ¶

设 A 为交换环，$\mathfrak{I}$ 为 A 的一个理想，且 S = 1 + $\mathfrak{I}$。证明，如果 A-模 M 关于 $\mathfrak{I}$ 是绝对 Hausdorff 的，则 S $^{-1}$ M = M，换言之，对于所有 $a \in$ S，$x \mapsto ax$ 是 M 到自身的双射。（先证明 M 关于 $\mathfrak{I}$-进拓扑为 Hausdorff 的假设蕴含 $x \mapsto ax$ 是单射；然后证明 M 的子模 aM 关于 $\mathfrak{I}$-进拓扑在 M 中稠密，并使用习题 1 (a)。）

## 解答

设 $a=1+t$，$t\in\mathfrak I$。若 $ax=0$，则 $x=-tx$，反复得 $x\in\mathfrak I^n M$ 对所有 $n$ 成立；分离性令 $x=0$。对任意 $x$，
$$
x-(1+t)\sum_{j=0}^{n-1}(-t)^j x=(-t)^n x\in\mathfrak I^n M,
$$
故 $aM$ 稠密。用第 1 题 (a) 取 $N=A,N'=aA$，其张量像即 $aM$，知它又闭。所以 $aM=M$，乘 $a$ 双射。这对每个 $a\in S$ 成立，正是 $M\to S^{-1}M$ 为同构的条件。

---
