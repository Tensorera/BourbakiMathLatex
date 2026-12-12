## 题面

由几何平均不等式导出不等式 (6)

$$
z _ {1} ^ {\alpha_ {1}} z _ {2} ^ {\alpha_ {2}} \dots z _ {n} ^ {\alpha_ {n}} \leqslant \alpha_ {1} z _ {1} + \dots + \alpha_ {n} z _ {n} \quad (\text {where} \sum_ {i = 1} ^ {n} \alpha_ {i} = 1)
$$

(FRV, III, §1, No. 1, Prop. 2)。（可化为 $M(f_i) = 1$ 对 $1 \leqslant i \leqslant n$ 成立的情形。）

## 解答

所求的 (6) 是
$M(\prod_i f_i^{\alpha_i})\le\prod_i M(f_i)^{\alpha_i}$。
先删掉零权项。对任意 $\epsilon>0$，置 $a_i=M(f_i)+\epsilon>0$、$g_i=f_i/a_i$，则 $M(g_i)\le1$。逐点的加权算术–几何平均不等式给 $\prod_i g_i^{\alpha_i}\le\sum_i\alpha_i g_i$。用 $M$ 的单调性和次加性，左边的 $M$ 至多 $\sum_i\alpha_iM(g_i)\le1$。乘回 $\prod_i a_i^{\alpha_i}$ 再令 $\epsilon\downarrow0$ 即得，也处理了某个 $M(f_i)=0$ 的情形。

---
