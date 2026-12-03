## 题面

证明次数为 $n$ 、属于 $\mathbf{F}_q[\mathbf{X}]$ 且在 $\mathbf{F}_q$ 中没有根的首一多项式的个数是 $q^{n - q}(q - 1)^q$ ，其中 $n \geqslant q$ （注意每个函数 $\mathbf{F}_q \to \mathbf{F}_q$ 都是多项式函数）。

## 解答

把每个 $n$ 次首一多项式唯一写成
$$
(X^q-X)Q(X)+R(X),\qquad \deg R<q,\quad Q\text{ 首一且 }\deg Q=n-q.
$$
它在 $\mathbf F_q$ 上与 $R$ 取值相同。评价映射 $R\mapsto(R(a))_{a\in\mathbf F_q}$ 是同构，因为次数小于 $q$ 的非零多项式不可能在全部 $q$ 个点为零，且两边维数同为 $q$。故使其无根的余式有 $(q-1)^q$ 个，而商有 $q^{n-q}$ 个，乘积即为所求。

---
