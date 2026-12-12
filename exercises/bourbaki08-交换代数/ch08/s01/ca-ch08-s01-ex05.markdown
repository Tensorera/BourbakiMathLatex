## 题面

**第 5 题**

若 A 是环（不必交换），M 是左 A-模，则以 Kdev(M) 表示按包含关系排序的 M 的子模集合的偏差。规定 $Kdev(A) = Kdev(A_s)$。

**a)** 若 N 是 A-模 M 的子模，则有

$$
\operatorname{Kdev} (\mathbf {M}) = \sup (\operatorname{Kdev} (\mathbf {N}), \operatorname{Kdev} (\mathbf {M} / \mathbf {N}))  .
$$

**b)** 假设 A 交换。若 p 和 q 是 A 的两个素理想，满足 p ⊂ q 且 p ≠ q，则有 dev(A/p) > dev(A/q)。（使用理想 p + Ax，其中 x 是 q - p 中的元素。）推导出 dim(A) ≤ Kdev(A)。

**c)** 假设 A 是交换诺特环。证明 dim(A) = Kdev(A)（对 dim(A) 作归纳，假设对于每个交换诺特环 B，只要 dim(B) < dim(A) 就有 Kdev(B) ≤ dim(B)；令 S 为 A 中不属于任何满足 dim(A) = dim(A/p) 的 A 的素理想 p 的元素 s 所成的集合；证明：对于每个有限生成 A-模 M，若 $S^{-1}M = 0$，则有 $\mathrm{Kdev}(\bar{\mathrm{M}}) < \dim(\mathrm{A})$；利用 $S^{-1}A$ 为 Artin 环这一事实，从而推出 $\mathrm{Kdev}(\mathrm{A}) \leqslant \dim(\mathrm{A})$。证明对每个有限生成 A-模 M 都有 $\dim(\mathrm{M}) = \mathrm{Kdev}(\mathrm{M})$。

## 解答

**a)** 子模包含序中，$N$ 的子模及 $M/N$ 的子模序分别嵌入 $M$ 的子模序（第二个通过逆像）。反过来，
\[
P\longmapsto(P\cap N,(P+N)/N)
\]
严格递增：若 $P\subset Q$ 且两坐标相同，对每个 $q\in Q$ 可减去一个 $p\in P$ 使差落入 $Q\cap N=P\cap N$，故 $P=Q$。由上一题的积公式得结论。

**b)** 这里 $\operatorname{dev}(A/\mathfrak p)$ 读作其理想序偏差 $\operatorname{Kdev}(A/\mathfrak p)$。令 $B=A/\mathfrak p$，取 $0\ne x\in\mathfrak q/\mathfrak p$。因 $B$ 为整环且 $x$ 非单位，$x^i B$ 严格递降；相邻区间的偏差均为 $\operatorname{Kdev}(B/xB)$，因可除去公因子 $x^i$。它至少为 $\operatorname{Kdev}(A/\mathfrak q)$（理想取逆像）。于是
\[
\operatorname{Kdev}(A/\mathfrak p)\ge\operatorname{Kdev}(A/\mathfrak q)+1.
\]
右边有限时偏差严格增加；若 $\operatorname{Kdev}(A/\mathfrak q)=+\infty$，两者都是 $+\infty$，原题的严格不等式须按此更正。沿任意有限素链迭代，起点商为非零环，最末一项偏差至少零，故链长不超过 $\operatorname{Kdev}(A)$。

**c)** 仅需处理维数有限的情形（无穷时用 b)）。设 $d=\dim A\ge0$，归纳假定低维情形。使 $\dim(A/\mathfrak p)=d$ 的素理想都是极小素理想，故只有有限个。令 $S$ 为它们并集的补集。与 $S$ 不交的素理想由有限素理想回避必包含于其中一个，故只能是该极小素理想本身。因此 $S^{-1}A$ 是零维 Noether 环，即 Artin 环。

若有限生成模 $P$ 有 $S^{-1}P=0$，单个 $s\in S$ 已零化 $P$。若 $P\ne0$，$A/\operatorname{Ann}P$ 的维数小于 $d$，因其素理想都包含 $s$。由归纳及 a)，有限生成的 $P$ 作为有限自由模的商，有 $\operatorname{Kdev}(P)\le\operatorname{Kdev}(A/\operatorname{Ann}P)<d$；$P=0$ 直接成立。任取 $A$ 的下降理想链，局部化后在 Artin 环中最终稳定，故每个充分靠后的相邻商均为这样的 $P$，偏差至多 $d-1$。当 $d=0$ 时相邻商就是零。由偏差定义得 $\operatorname{Kdev}(A)\le d$，与 b) 合成等号。

对一般有限生成 $M$，置 $B=A/\operatorname{Ann}M$、取一组有限生成元 $m_i$，则 $M$ 是 $B^r$ 的商，而 $B$ 由 $b\mapsto(bm_i)_i$ 嵌入 $M^r$。由 a) 在两边比较，$\operatorname{Kdev}(M)=\operatorname{Kdev}(B)=\dim B$，最后一项正是有限生成模的支撑维数 $\dim M$。

---
