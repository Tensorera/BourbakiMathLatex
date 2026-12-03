## 题面

设 G 是满足下列条件的拓扑群：$(R_{I})$ G 连通。

$(R_{\mathrm{II}})$ 补集 $G^{*}$ （单位元 $e$ 在 $G$ 中的补集）不连通。

则存在 G 到 R 上的连续双射同态（换言之，G 代数同构于 R，且其拓扑细于 R 的拓扑）。证明分几步进行：

a) 设 $(\mathbf{U}_i)_{1 \leqslant i \leqslant n}$ 是 $\mathbf{G}^*$ 分成 $\mathbf{G}^* (n \geqslant 2)$ 中开集的一个划分。证明每个 $\mathbf{U}_i$ 在 $\mathbf{G}$ 中是开的，$e$ 属于每个 $\overline{\mathbf{U}}_i$ ，并且 $\mathbf{G}$ 是豪斯多夫的。由此推出，$\overline{\mathbf{U}}_i = \mathbf{U}_i \cup \{e\}$ 在 $\mathbf{G}$ 中的闭包都是连通的（第 I 章，§ 11，习题 4）。

b) 设 A 是 $U_{i}$ 的一个连通分支。证明对每个指标 $j \neq i$ ，有 $A^{-1}\overline{U}_{j} = A^{-1}$ （注意 $A^{-1}\overline{U}_{j}$ 连通且包含 $A^{-1}$ ，并且 $A^{-1}\overline{U}_{j} \subset G^{*}$ 只要 $j \neq i$）。

c) 证明 n 必等于 2[对每个指标 i = 1, 2, \ldots, n，取 $A_{i}$ 为 $U_{i}$ 的一个分支；若 $j \neq i$ ，则由 b) 有 $A_{i}^{-1}A_{j} \subset A_{i}^{-1}$ ，$A_{j}^{-1}A_{i} \subset A_{j}^{-1} \subset U_{j}^{-1}$ ，从而 $A_{i}^{-1} \subset U_{j}$]。由此推出：$G^{*}$ 恰有两个分支 A 与 B，并且 $B = A^{-1}$ ，$\overline{A} = \complement(A^{-1})$ 。

d) 关系 $yx^{-1} \in \overline{\mathbf{A}}$ 是一个序关系，它使 $\mathbf{G}$ 成为全序群（证明 $\overline{\mathbf{A}}^2 = \overline{\mathbf{A}}$ ，并且 $x\overline{\mathbf{A}}x^{-1} = \overline{\mathbf{A}}$ 对所有 $x \in \mathbf{G}$ 成立）。

e) 拓扑 $\mathfrak{C}_0(\mathbf{G})$ 粗于给定的拓扑 $\mathfrak{C}$ （$\mathbf{G}$ 上的）（注意 $\mathbf{A}$ 关于 $\mathfrak{C}$ 是开的）。

利用上面的习题 2 以及第 1 章，§ 11，第 2 小节，命题 4 完成证明。[参见第 VI 章，§ 1，习题 12 b)。]

f) 证明：若再假设 G 是局部紧的或局部连通的，则 G 同构于 R。

## 解答

---
