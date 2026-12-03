## 题面

设 $\Delta = \det(\alpha_{ij})$ 是矩阵 $U$ （$n$ 阶）的行列式， $\sigma$ 是属于 $\mathfrak{S}_n$ 的一个置换；对每个指标 $i$ ( $1 \leqslant i \leqslant n$ )，令 $\Delta_i$ 为把元素 $\alpha_{ij}$ 在 $U$ 中换成 $\alpha_{i,\sigma(j)}$ （对 $1 \leqslant j \leqslant n$）所得的行列式；若 $p$ 是在置换 $\sigma$ 下不变的指标的个数，证明这 $n$ 个行列式 $\Delta_i$ ( $1 \leqslant i \leqslant n$ ）之和等于 $p\Delta$ （方法与习题 7 相同）。

## 解答

令 $P$ 为使 $UP$ 的第 $j$ 列等于 $U$ 的第 $\sigma(j)$ 列的置换矩阵。$\det(U+tUP)$ 的 $t$ 一次系数，按行展开正是 $\sum_i\Delta_i$。另一方面 $\det(U+tUP)=\det U\,\det(I+tP)$，而后者中 $\det(I+tP)$ 的一次系数为 $\operatorname{Tr}(P)$，即 $\sigma$ 的不动点数 $p$。比较系数即得。

---
