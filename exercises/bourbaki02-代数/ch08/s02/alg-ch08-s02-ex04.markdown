## 题面

设 M 是一个 A-模，p 与 q 是 M 的两个投影算子。

a) 我们有 $p(\mathrm{M}) \subset q(\mathrm{M})$ 当且仅当 qp = p；核 $\operatorname{Ker}(p)$ 包含于 $\operatorname{Ker}(q)$ 当且仅当 qp = q。

b) 和 $p + q$ 是投影算子当且仅当 pq = -qp。若 $p + q$ 是投影算子，且在 M 中关系 2x = 0 蕴含 x = 0，则我们有 pq = 0 与 qp = 0。

c) 证明下列性质等价：

(i) 我们有 $pq = qp$。

(ii) 我们有 $q(p(\mathbb{M})) \subset p(\mathbb{M})$ 与 $q(\operatorname{Ker}(p)) \subset \operatorname{Ker}(p)$ 。

(iii) 存在 M 的两两正交的投影算子的序列 $(p_1, p_2, p_3, p_4)$，使得 $p = p_1 + p_2$、$q = p_1 + p_3$，且 $1_{\mathrm{M}} = p_1 + p_2 + p_3 + p_4$ 。

这样的序列（当它存在时）是唯一的：我们有 $p_{1} = pq$ 。

## 解答

**a)** $q$ 在自身像上恒等，所以 $p(M)\subset q(M)$ 等价于 $qp=p$。又 $qp=q$ 等价于 $q(1-p)=0$，而 $(1-p)(M)=\ker p$，给出第二式。

**b)** 展开 $(p+q)^2$ 可知它为投影当且仅当 $pq+qp=0$。在此等式分别左乘 $p$ 和右乘 $p$，得到 $pq=-pqp=qp$。于是 $2pq=0$；若 $M$ 无 $2$ 挠元，则 $pq=qp=0$。

**c)** 若 $p,q$ 交换，$q$ 保持 $p$ 的像与核。反过来，在分解 $M=p(M)\oplus\ker p$ 中，$p$ 在两个因子上分别是恒等和零，故任何同时保持两因子的 $q$ 都与 $p$ 交换。交换时取
$$
p_1=pq,\qquad p_2=p(1-q),\qquad p_3=(1-p)q,\qquad p_4=(1-p)(1-q).
$$
它们两两正交，且满足题给各加法关系。反过来，由正交性展开得到 $pq=qp=p_1$，其余三个由加法等式唯一确定。

---
