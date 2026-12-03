## 题面

设 $\mathbf{K}$ 为一个交换域。证明：

$$
[ \mathbf {K} (\mathrm{T}): \mathbf {K} ] = \operatorname{Sup} (\operatorname{Card} (\mathbf {K}), \operatorname{Card} (\mathbf {N})).
$$

(利用 $1 / (T - a)$ （ $a \in \mathbf{K}$ ）的线性无关性，来表明

$$
[ \mathrm{K} (\mathrm{T}): \mathrm{K} ] \geqslant \operatorname{Card} (\mathrm{K}).)
$$

## 解答

$1,T,T^2,\ldots$ 线性无关，故维数至少是 $\aleph_0$。对不同的 $a_1,\ldots,a_r\in K$，若 $\sum_i c_i/(T-a_i)=0$，乘以 $\prod_i(T-a_i)$ 后代入 $T=a_j$，得到 $c_j\prod_{i\ne j}(a_j-a_i)=0$，故所有 $c_j=0$。因此维数也至少为 $|K|$。

设 $\kappa=\max(|K|,\aleph_0)$。多项式由有限个系数决定，故 $|K[T]|\le\kappa$。每个有理分式由两个多项式表示，故 $|K(T)|\le\kappa^2=\kappa$。任一基都是 $K(T)$ 的子集，所以维数至多为 $\kappa$，合并两向不等式即得结论。

---
