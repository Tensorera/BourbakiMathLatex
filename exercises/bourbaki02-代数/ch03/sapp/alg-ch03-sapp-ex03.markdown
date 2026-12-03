## 题面

设 $\mathbf{F}$ 是一个交错 Cayley A-代数，其中关系 $2x = 0$ 蕴含 $x = 0$ 。证明如果 $x \in \mathbf{F}$ 是可逆的，则对所有 $y, z, t$ （在 $\mathbf{F}$ 中），

$$
(\mathrm{N} (x) + \mathrm{N} (y)) (\mathrm{N} (z) + \mathrm{N} (t)) = \mathrm{N} (x \bar {z} + y \bar {t}) + \mathrm{N} (x t - (x z) (x ^ {- 1} y))
$$

（利用习题 1 和习题 2）。

## 解答

用 $q$ 简记范数 $N$。在交错 Cayley 代数中 $\bar a\in A1+Aa$，故 $(ba)\bar a=b(a\bar a)$，以及含 $a,\bar a$ 在相邻两处的类似结合式均成立。由上一题的 Moufang 恒等式，
$$
(ab)(\bar b\bar a)
=T(a)(ab)\bar b-(ab)(\bar b a)
=T(a)q(b)a-q(b)a^2=q(a)q(b)1.
$$
因此 $q$ 乘法性成立。若 $x$ 可逆，$q(x)$ 为单位，且 $x^{-1}=q(x)^{-1}\bar x$，可由 $x\bar x=q(x)1$ 及相邻结合式核对。设 $s=x^{-1}y$，于是 $xs=y$、$\bar y=\bar s\bar x$，且 $q(x)q(s)=q(y)$。

由 $q(u+v)=q(u)+q(v)+T(u\bar v)$，题目右边两项的纯范数部分相加正是左边。所剩只需证明两个混合项相等，即
$$
T((x\bar z)(t\bar y))=T((xt)(\bar s(\bar z\bar x))).
$$
迹满足 $T(ab)=T(ba)$（将 $\bar a,\bar b$ 写成迹减原元即可展开核对），并由习题 1，三个因子的迹不受括号位置影响。因此左边可写为 $T(((t\bar y)x)\bar z)$；右边可先把最后的 $\bar x$ 轮转到开头，再重加括号，写为 $T((\bar x((xt)\bar s))\bar z)$。

最后将 Moufang 恒等式应用于 $x,t,\bar s\bar x$，得到
$$
(xt)((\bar s\bar x)x)=x(t(\bar s\bar x))x.
$$
左边内括号为 $q(x)\bar s$。两边再左乘 $\bar x$，并用 $\bar x,x$ 的相邻结合性和柔性律，得到
$q(x)\bar x((xt)\bar s)=q(x)(t(\bar s\bar x))x$。消去单位 $q(x)$，再用 $\bar s\bar x=\bar y$，即证明两个混合项相等。

---
