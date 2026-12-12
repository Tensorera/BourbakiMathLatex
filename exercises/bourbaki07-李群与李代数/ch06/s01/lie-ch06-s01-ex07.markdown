## 题面

**第 7 题**

下文考虑的所有根系都相对于实向量空间。我们用 $(x|y)$ 表示在 Weyl 群下不变的标量积（参见第 3 号）。

根系的连通指标等于其 Cartan 矩阵的行列式。（利用第 10 号的公式 (14)。另一方面证明：在带有标量积的实向量空间中，若 $(\varepsilon_1, \ldots, \varepsilon_n), (\varepsilon_1', \ldots, \varepsilon_n')$ 是满足 $(\varepsilon_i | \varepsilon_j') = \delta_{ij}$ 的两个基，则 $\det_{(\varepsilon_1, \ldots, \varepsilon_n)} (\varepsilon_1', \ldots, \varepsilon_n') > 0$。）

## 解答

以基本权 \(\omega_i\) 为 \(P(R)\) 的 \(\mathbb Z\)-基，以简单根 \(\alpha_j\) 为 \(Q(R)\) 的 \(\mathbb Z\)-基，则 \(\alpha_j=\sum_i\langle\alpha_j,\alpha_i^\vee\rangle\omega_i\)。故 \([P(R):Q(R)]\) 是 Cartan 矩阵行列式的绝对值。矩阵是简单根的正定 Gram 矩阵左乘正对角矩阵 \(\operatorname{diag}(2/\|\alpha_i\|^2)\)（或其转置，随 Cartan 约定），故行列式为正，正是连接指标。

若 \(\varepsilon_j'\) 是 \(\varepsilon_i\) 的度量对偶基，则变换矩阵是 Gram 矩阵的逆，因此其行列式也为正。

---
