## 题面

设 A 是空间 $\mathbf{R}^n$ 的一个子集。

**a)** 证明：A 的凸包与形如 $\sum_{i=0}^{n} \lambda_i x_i$ 的点所成之集一致，其中 $x_i \in \mathbf{A}$、$\lambda_i \geqslant 0$（对 $0 \leqslant i < n$），且 $\sum_{i=0}^{n} \lambda_i = 1$。（先建立下述引理：若 $p + 1$ 个点 $x_i$（$0 \leqslant i \leqslant p$）构成一个仿射相关的系（也就是说，存在关系 $\sum_{i=0}^{p} \beta_i x_i = 0$，其中诸 $\beta_i$ 不全为零，且 $\sum_{i=0}^{p} \beta_i = 0$），又若 $x = \sum_{i=0}^{p} \alpha_i x_i$，其中诸 $\alpha_i$ 均 $\geqslant 0$ 且 $\sum_{i=0}^{p} \alpha_i = 1$，则存在一个指标 $k \leqslant p$ 与 $p$ 个数 $\gamma_i$（$0 \leqslant i \leqslant p$，$i \neq k$），使得 $\gamma_i \geqslant 0$ 对一切 $i$ 成立、$\sum_{i \neq k} \gamma_i = 1$，且 $x = \sum_{i \neq k} \gamma_i x_i$；为此，比较诸 $\alpha_i / \beta_i$ 中有定义的那些。）b) 设 $a$ 是 A 的凸包中的一点，它不属于 A 的任何至多含 $n$ 个点的子集的凸包。证明：此时 A 至少含有 $n + 1$ 个连通分支。（不妨设 $a = 0$；设 $(b_i)_{0 \leqslant i \leqslant n}$ 是 A 中 $n + 1$ 个仿射无关的点所成的族，使得 0 属于诸 $b_i$ 的凸包（参见 a)）。对每个指标 $i$，设 $C_i$ 为由诸 $b_j$（其中 $j \neq i$）生成的、以 0 为顶点的尖凸锥；证明 A 不与任何一个锥 - $C_i$ 的边界相交。）c) 若 C 是 $\mathbf{R}^n$ 中以 0 为顶点的尖锥，证明：C 的凸包是形如 $\sum_{i=1}^{n} x_i$ 的点所成之集，其中 $x_i \in C$（$1 \leqslant i \leqslant n$）。

## 解答

**a)** 末项系数 $\lambda_n$ 同其他系数一样须非负。对仿射相依的表示，置 $t=\min_{\beta_i>0}\alpha_i/\beta_i$。因为 $\sum\beta_i=0$ 而系数不全为零，最小值的指标集非空。令 $\gamma_i=\alpha_i-t\beta_i$，则它们非负、和为 $1$、表示同一点，而且至少一项为零。逐次消去零项和相依项，即把任意有限凸组合缩至至多 $n+1$ 项。必要时用零系数补齐。反之每个这样的组合都属于凸包。

**b)** 平移使 $a=0$。按 a) 取仿射无关的 $b_0,\ldots,b_n$，使 $\sum_i\alpha_i b_i=0$、$\alpha_i>0$、$\sum_i\alpha_i=1$；正性来自极少点数的假设。任何 $n$ 个 $b_i$ 线性无关，因为 $(b_i)$ 的线性关系空间正好由 $(\alpha_i)$ 生成。每个 $x\in\mathbf R^n$ 可写成 $-\sum_i t_i b_i$；给 $(t_i)$ 减去 $\min_i(t_i/\alpha_i)(\alpha_i)$ 后，所有 $t_i\ge0$ 且至少一个为零。这一系数族唯一。由此 $-C_i$ 覆盖空间，其内部为仅 $t_i=0$ 的点类，边界具有至少两个零系数。若 $x\in A$ 遇到某个这样的边界，$x+\sum_i t_i b_i=0$ 给出 $0$ 为 A 中至多 $n$ 点的凸组合，矛盾。每个 $b_i$ 位于相应 $-C_i$ 的内部（用 $\alpha_i b_i=-\sum_{j\ne i}\alpha_j b_j$），故这 $n+1$ 个不交开部分均和 $A$ 相交，且它们在 $A$ 中的交集构成分割。每个连通分支只能落入其中一个部分。

**c)** $n\ge1$ 时，因 $C$ 是以 $0$ 为顶点的锥，$\operatorname{conv} C$ 等于所有有限非负线性组合的集合。若一个组合有超过 $n$ 个正系数项，取这些向量的一项非零线性关系，把关系换号使某系数正，再和 a) 一样从原系数减去最大许可倍的关系，消去一项。最后得到至多 $n$ 个非负倍的向量之和，它们仍各在 $C$ 中。用零补齐即可；反向包含可将和先除以 $n$ 写成凸组合，再用凸包为锥。零维情形只有零点。

---
