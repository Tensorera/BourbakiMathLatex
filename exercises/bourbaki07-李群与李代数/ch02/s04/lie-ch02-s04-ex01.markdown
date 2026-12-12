## 题面

**第 1 题**

在下列习题中，字母 G 表示一个群。

设 $(\mathbf{G}_n)$ 是 $G$ 上的一个整中心滤过。证明李代数 $\mathrm{gr}(G)$ 由 $\mathrm{gr}_1(G)$ 生成，当且仅当 $\mathbf{G}_n = \mathbf{G}_{n+1}.\mathbf{C}^n\mathbf{G}$ 对所有 $n \geqslant 1$ 成立。在此情形，证明 $\mathbf{G}_n = \mathbf{G}_m.\mathbf{C}^n\mathbf{G}$ 对 $m > n$ 成立，并推出 $(\mathbf{G}_n) = (\mathbf{C}^n\mathbf{G})$，若存在整数 $m$ 使 $\mathbf{G}_m = \{\varepsilon\}$。

## 解答

写 $C^1G=G$、$C^{n+1}G=(G,C^nG)$。它是群的最小整中心滤过，故 $C^nG\subset G_n$。关联分次中由一次项生成的李子代数，其次数 $n$ 分量正是 $C^nG$ 在 $G_n/G_{n+1}$ 中的像。事实上，$C^nG$ 由长度 $n$ 的嵌套交换子模 $C^{n+1}G$ 生成，而其像按定义就是一次类的相同嵌套李括号。于是生成条件等价于每个这样的像都满，即 $G_n=G_{n+1}C^nG$。逐次代入，并用 $C^jG\subset C^nG$（$j>n$），即得 $G_n=G_m C^nG$。若 $G_m=\{e\}$，则较小指标由此有 $G_n=C^nG$，较大指标两边都为单位群。

---
