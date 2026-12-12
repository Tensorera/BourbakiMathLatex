## 题面

设 H 与 K 是 $R^{n}$ 的两个离散子群，使得 $H + K$ 是闭子群。证明 $H + K$ 此时是离散的，并且 $r(\mathrm{H}) + r(\mathrm{K}) = r(\mathrm{H} \cap \mathrm{K}) + r(\mathrm{H} + \mathrm{K})$ 。（设 V 是 $R^{n}$ 中由 $H \cap K$ 生成的向量子空间；利用习题 3，把 H 分解为 $V \cap H$ 与一个离散群 $H_{1}$ 的直和，把 K 分解为 $V \cap K$ 与一个离散群 $K_{1}$ 的直和；然后证明和 $H_{1} + K_{1}$ 是直和，并利用习题 2。）

## 解答

$H,K$ 皆为有限生成离散群，故 $H+K$ 可数。闭子群结构定理将 $H+K$ 分成某实向量子空间与离散格的直和。可数性迫使向量子空间为零，因此 $H+K$ 离散。所有这些离散群的秩等于其 $\mathbf Q$-跨度的维数。并且
\[
\operatorname{span}_{\mathbf Q}H\cap\operatorname{span}_{\mathbf Q}K
=\operatorname{span}_{\mathbf Q}(H\cap K),
\]
因为对同时写成两种有理线性组合的向量，可乘一个公共正整数使它同时属于两个群。应用向量空间维数公式，即得所求等式。

---
