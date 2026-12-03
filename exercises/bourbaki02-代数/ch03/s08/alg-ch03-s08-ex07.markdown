## 题面

设 $\Delta = \det(\alpha_{ij})$ 是 n 阶矩阵 U 的行列式；对每个指标 i（ $1 \leqslant i \leqslant n$ ），令 $\Delta_i$ 表示将 U 中的元素 $\alpha_{ij}$ 乘以 $\beta_j$ （对 $1 \leqslant j \leqslant n$）后所得的行列式。证明这 n 个行列式 $\Delta_i$ ( $1 \leqslant i \leqslant n$ ）之和等于 $(\beta_1 + \beta_2 + \cdots + \beta_n)\Delta$ （按指标 i 的行展开 $\Delta_i$ ）。

## 解答

用 Leibniz 公式，对每个置换 $\sigma$，$\Delta_i$ 中与它对应的项等于 $\Delta$ 中该项乘 $\beta_{\sigma(i)}$。对 $i$ 求和时，这一系数等于 $\sum_j\beta_j$，与 $\sigma$ 无关，故 $\sum_i\Delta_i=(\sum_j\beta_j)\Delta$。

---
