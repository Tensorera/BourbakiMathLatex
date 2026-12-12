## 题面

**第 15 题** ¶

设 q 是环 A 中的准素理想，p 是它的根。证明在多项式环 B = A[X] 中，理想 Bq 是准素的，且其根为理想 Bp。（设 $f(X) = \sum_{j} a_j X^j$ 与 $g(X) = \sum_{j} b_j X^j$ 是两个非常数多项式，满足 $fg \in Bq$ 且 $f \notin Bp$ 。设 $a_m$ 是不属于 p 的最小下标系数；设 a 是由 $a_0, a_1, \ldots, a_{m-1}$ 生成的 A 的理想；则存在整数 k 使 $a^k \subset q$ 。设 $q_i$ 是 $a^{k-i}$ 在 q 中的传递子（$i \leqslant k$）。对 i 作归纳证明 $g \in Bq_i$ ，用反证法论证。

## 解答

先模 $\mathfrak q$，可设 $\mathfrak q=0$，且 $\mathfrak p$ 为由幂零元组成的素理想，$\mathfrak p$ 外的元素均乘法单射。若 $f\notin\mathfrak p[X]$，取它的第一个不在 $\mathfrak p$ 内的系数 $a_m$，写 $f=h+X^m f_0$，其中 $h$ 的各系数幂零，$f_0$ 的常数项为 $a_m$。有限个幂零系数生成幂零理想，故 $h^k=0$ 对某个 $k$ 成立。若 $fg=0$，则 $(X^m f_0)^k g=(-h)^kg=0$。但 $f_0$ 乘法单射，因为与任一非零 $g$ 相乘，$g$ 的最低非零项的系数只需乘正则元 $a_m$；$X$ 也正则，故 $g=0$。另一方面，$\mathfrak p[X]$ 中任一多项式幂零，而商 $(A/\mathfrak p)[X]$ 整，故它恰是根。这给所求准素性，拉回原环即得。

---
