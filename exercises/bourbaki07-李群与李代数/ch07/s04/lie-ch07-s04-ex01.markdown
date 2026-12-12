## 题面

**第 1 题**

假定所有李代数及其上的模均在 $k$ 上有限维；从 §3 起，假定 $k$ 的特征为零。

记号与假定同 §4 第 1、2、3 节。

取 $\mathrm{G} = \mathbf{GL}_{n}(k), n \geq 0.$

**a)** 证明 $r_{\mathrm{Ad}}^0 (g) = n$ 对一切 $g \in \mathrm{G}$ 成立。

**b)** 证明元素 $g \in G$ 正则，当且仅当其特征多项式 $\mathrm{P}_{g}(\mathrm{T}) = \det(\mathrm{T} - g)$ 可分；这等价于说 $\mathrm{P}_{g}(\mathrm{T})$ 的判别式（《代数学》第四章 §1 第 10 节） $\neq 0$ 。

## 解答

**(a)** 若 $g$ 在代数闭包中的本征值（带重数）为 $\lambda_1,\ldots,\lambda_n$，则在 $\mathfrak{gl}_n\simeq V\otimes V^*$ 上，$\operatorname{Ad}g$ 的本征值为所有 $\lambda_i/\lambda_j$，由各取三角基可见。若不同本征值的重数为 $m_1,\ldots,m_s$，则
$$
r_{\operatorname{Ad}}(g)=\sum_{i=1}^s m_i^2\ge n,
$$
且等号恰在所有 $m_i=1$ 时。判别式是矩阵条目的非零多项式，因为取互异非零对角项可使它非零。在所考虑的非离散域上，非零多项式零集没有内点，故任意 $g$ 的任意邻域都含判别式非零的矩阵。所以 $r_{\operatorname{Ad}}^0(g)=\liminf_{u\to g}r_{\operatorname{Ad}}(u)=n$。零阶一般线性群是平凡群，公式也成立。

**(b)** 由（a），正则恰是 $r_{\operatorname{Ad}}(g)=n$，也就是所有本征值互异，等价于特征多项式可分、判别式非零。

---
