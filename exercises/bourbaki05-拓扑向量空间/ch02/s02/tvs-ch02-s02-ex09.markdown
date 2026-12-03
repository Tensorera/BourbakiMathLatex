## 题面

设 A 是空间 $\mathbf{R}^n$ 的一个子集。

**a)** 证明：A 的凸包与形如 $\sum_{i=0}^{n} \lambda_i x_i$ 的点所成之集一致，其中 $x_i \in \mathbf{A}$、$\lambda_i \geqslant 0$（对 $0 \leqslant i < n$），且 $\sum_{i=0}^{n} \lambda_i = 1$。（先建立下述引理：若 $p + 1$ 个点 $x_i$（$0 \leqslant i \leqslant p$）构成一个仿射相关的系（也就是说，存在关系 $\sum_{i=0}^{p} \beta_i x_i = 0$，其中诸 $\beta_i$ 不全为零，且 $\sum_{i=0}^{p} \beta_i = 0$），又若 $x = \sum_{i=0}^{p} \alpha_i x_i$，其中诸 $\alpha_i$ 均 $\geqslant 0$ 且 $\sum_{i=0}^{p} \alpha_i = 1$，则存在一个指标 $k \leqslant p$ 与 $p$ 个数 $\gamma_i$（$0 \leqslant i \leqslant p$，$i \neq k$），使得 $\gamma_i \geqslant 0$ 对一切 $i$ 成立、$\sum_{i \neq k} \gamma_i = 1$，且 $x = \sum_{i \neq k} \gamma_i x_i$；为此，比较诸 $\alpha_i / \beta_i$ 中有定义的那些。）b) 设 $a$ 是 A 的凸包中的一点，它不属于 A 的任何至多含 $n$ 个点的子集的凸包。证明：此时 A 至少含有 $n + 1$ 个连通分支。（不妨设 $a = 0$；设 $(b_i)_{0 \leqslant i \leqslant n}$ 是 A 中 $n + 1$ 个仿射无关的点所成的族，使得 0 属于诸 $b_i$ 的凸包（参见 a)）。对每个指标 $i$，设 $C_i$ 为由诸 $b_j$（其中 $j \neq i$）生成的、以 0 为顶点的尖凸锥；证明 A 不与任何一个锥 - $C_i$ 的边界相交。）c) 若 C 是 $\mathbf{R}^n$ 中以 0 为顶点的尖锥，证明：C 的凸包是形如 $\sum_{i=1}^{n} x_i$ 的点所成之集，其中 $x_i \in C$（$1 \leqslant i \leqslant n$）。

## 解答

---
