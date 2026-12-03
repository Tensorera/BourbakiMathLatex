## 题面

设 $\mathbf{A}$ 是一个交换环， $\mathfrak{U}$ 是其极大理想的交集。

(a) 证明典范同态 $\mathbf{A}^* \to (\mathbf{A} / \mathfrak{U})^*$ 是满射的，且其核为 $1 + \mathfrak{U}$ 。

(b) 假设 A 的极大理想之集 M 是有限的，且 A\* 是有限的。由此推出 A 是有限的（把 § 8 第 10 号的命题 8 应用于 A/U）。

(c) 由此推出素数集合是无限的（注意 $\mathbf{Z}^{*} = \{1, -1\}$）。

(d) 假设 A\* 是有限的，且对每个极大理想 m，A/m 都是有限的。能否由此推出 A 是有限的？A 是可数的？

## 解答

**(a)** 若 $u\in\mathfrak U$，$1+u$ 不属于任何极大理想，所以可逆。若 $\bar a$ 在 $A/\mathfrak U$ 中可逆，取 $b$ 使 $ab\in1+\mathfrak U$，于是 $a$ 可逆，逆元为 $b(ab)^{-1}$。这同时证明满射性和核为 $1+\mathfrak U$。

**(b)** 极大理想两两互素，由中国剩余定理，

$$
A/\mathfrak U\simeq \prod_{\mathfrak m\in M}A/\mathfrak m.
$$

由 (a)，此商环的单位群有限。它是各因子域乘法群的积，故每个因子的非零元集合有限。因 $M$ 有限，商环有限。又 $1+\mathfrak U$ 是有限单位群的子群，故 $\mathfrak U$ 有限。每个加法陪集和 $\mathfrak U$ 等势，所以 $A$ 有限。

**(c)** 在 $\mathbb Z$ 中单位只有 $\pm1$，极大理想恰为素数生成的理想。若素数只有有限个，则由 (b) 得 $\mathbb Z$ 有限，矛盾。

**(d)** 两种结论都不能推出。取 $A=\mathbb F_2^{\mathbb N}$，它的单位群只有一元，因为可逆性逐坐标判断。$A$ 是布尔环，所以由习题 8(c)，每个极大理想的剩余域都同构于 $\mathbb F_2$。然而 $A$ 与 $\mathfrak P(\mathbb N)$ 等势，不可数。

---
