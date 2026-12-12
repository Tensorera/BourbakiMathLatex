## 题面

在 $\mathbf{R}^2$ 中，考察由 $2m$ 个形如 $(a_i, b_i')$、$(a_i, b_i'')$ 的点所成的集，其中 $b_i' \leqslant b_i''$（$1 \leqslant i \leqslant m$）。设 $n$ 是一个整数 $< m - 2$。为使存在一个多项式 $\mathrm{P}(x)$（次数 $\leqslant n$），满足 $b_i' \leqslant \mathrm{P}(a_i) \leqslant b_i''$（对 $1 \leqslant i \leqslant m$），只需：对每个族 $(i_k)_{1 \leqslant k \leqslant n + 2}$（由 $n + 2$ 个指标 $i$ 组成），存在一个多项式 $\mathrm{Q}(x)$（次数 $\leqslant n$），使得 $b_{i_k}' \leqslant \mathrm{Q}(a_{i_k}) \leqslant b_{i_k}''$ 对每个整数 $k$（$1 \leqslant k \leqslant n + 2$）成立。（利用习题 21, a)。）

## 解答

把次数 $\le n$ 的实多项式视为系数空间 $\mathbf R^{n+1}$。第 $i$ 个约束是两个线性半空间的交，因为 $P\mapsto P(a_i)$ 是线性泛函。题设正是其中任意 $n+2$ 个凸约束集有交，有限 Helly 定理（第 21 题）给出全部约束的公共解。

---
