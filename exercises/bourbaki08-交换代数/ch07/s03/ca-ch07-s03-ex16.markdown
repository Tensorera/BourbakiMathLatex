## 题面

**第 16 题**

设 B 是一个剩余域为有限域且不是素域的离散赋值环；设  是$k_{0}$ k 的素子域，A 是 B 的子环，由剩余域中类属于  的元素组成。设  是 B 的$k_{0}$一个$\pi$一致化元， 是 $(\theta_{i})_{1\leq i\leq m}$B 的一组可逆元素，使得  的模  的类$\bar{\theta}_{i}$  $\pi$构成$\theta_{i}$ k＾* 模  的代表系$k^{*}$。证$k_{0}^{*}$明元素  和元素$p_{i}=\theta_{i}\pi$  在 A $\pi$中都是极端元，且 A 中每个元素都是一个可逆元素与  及  的幂的$p_{i}$乘$\pi$积，尽管 A 不是整闭的。

## 解答

记 $v$ 为 $B$ 的归一化赋值。$A^\times$ 恰由剩余类在 $k_0^\times$ 的元素组成，而 $A$ 的非零非单位恰是赋值为正的元素。于是每个赋值为 $1$ 的元素，包括 $\pi$ 与各 $p_i$，都不可约。

任一非零非单位写成 $u\pi^n$，其中 $u\in B^\times$、$n\ge1$。按剩余类选 $\theta_i$ 使 $u/\theta_i$ 的剩余类在 $k_0^\times$，则
$$
u\pi^n=(u/\theta_i)p_i\pi^{n-1},\qquad u/\theta_i\in A^\times.
$$
这给出所需分解。单位情形取因子重数均为零。

选 $b\in B$ 的剩余类属于 $k\setminus k_0$。因 $\pi b\in A$，有 $b\in\operatorname{Frac}A$，而 $b\notin A$。令 $q=|k|$，则 $b^q-b\in\pi B\subset A$，故 $b$ 满足首一多项式 $X^q-X-(b^q-b)\in A[X]$。因此 $A$ 不是整闭环。

---
