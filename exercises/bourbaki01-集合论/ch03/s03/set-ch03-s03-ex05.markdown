## 题面

让 $(\lambda_{t})_{t\in I}$ 是序型族（§2，习题 13），由有序集 I 索引。证明

$$
\operatorname{Card} \left(\sum_ {i \in I} \lambda_ {i}\right) = \sum_ {i \in I} \operatorname{Card} \left(\lambda_ {i}\right)
$$

并且，如果 I 是良序的，

$$
\operatorname{Card} \left(\underset {i \in I} {\mathbf {P}} \lambda_ {i}\right) = \underset {i \in I} {\mathbf {P}} \operatorname{Card} \left(\lambda_ {i}\right).
$$

## 解答

取有序集 $E_i$ 实现 $\lambda_i$。序数和的底集是不交并 $\coprod_i E_i$，其基数按定义就是 $\sum_i|E_i|$。若 $I$ 良序，字典积只是对 $\prod_i E_i$ 赋予指定次序，底集不变，其基数是 $\prod_i|E_i|$。并且序型的任意代表的基数相同，因为序同构总是双射。因此这两式就是题中的式子。

---
