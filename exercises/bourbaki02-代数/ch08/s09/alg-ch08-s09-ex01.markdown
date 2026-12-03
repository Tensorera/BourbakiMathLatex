## 题面

设 $\mathrm{K}$ 是一个特征为 $p$ 的交换域，$\mathrm{M}$ 是一个 $p$-准素 $\mathbf{Z}$-模，$\mathrm{A}$ 是群 $\mathrm{M}$ 在 $\mathrm{K}$ 上的代数，$\mathfrak{m}$ 是元素 $\sum_{m} a_{m} e_{m}$（属于 $\mathrm{A}$，参见 III, §2, No. 6, 第 446 页）中满足 $\sum_{m} a_{m} = 0$ 者所成的集。

a) 证明 A 是一个局部环，其极大理想为 $\mathfrak{m}$，并且 $\mathfrak{m}$ 是一个诣零理想（参见 VIII, 第 41 页，习题 10）。

b) 此外，假设位似 $p_{\mathrm{M}}$ 是满射。证明我们有 $\mathfrak{m} = \mathfrak{m}^2$。

## 解答

**a)** 增广映射 $A\to K$、$\sum a_m e_m\mapsto\sum a_m$ 是满同态，核为 $\mathfrak m$。任一 $\mathfrak m$ 的元素落在有限生成子群 $H\subset M$ 的群代数内，而 $H$ 是有限交换 $p$-群。选生成元 $h_j$，其增广理想由 $e_{h_j}-1$ 生成。由于 $(e_{h_j}-1)^{p^{r_j}}=e_{p^{r_j}h_j}-1=0$（$p^{r_j}h_j=0$），这些可交换生成元生成一个幂零理想。因此 $\mathfrak m$ 的每个元素都幂零。任何不在 $\mathfrak m$ 中的元素等于非零标量加幂零元，故可逆，所以 $A$ 局部且唯一极大理想为 $\mathfrak m$。

**b)** $\mathfrak m$ 由 $e_m-1$ 生成。若 $m=ph$，则 $e_m-1=(e_h-1)^p\in\mathfrak m^2$。满射性使这适用于每个生成元，故 $\mathfrak m=\mathfrak m^2$。

---
