## 题面

**第 2 题** \*

设 K 是交换域，A 是以 Q 为阶群的赋值环，由“形式幂级数” $\sum_{r} c_r T^r$ 组成，其中 $c_r \in K$ ，$r \in \mathbf{Q}_+$ ，且诸 $r$ 中使 $c_r \neq 0$ 者所成的集是良序的。设 $\alpha$ 是无理数 $>0$ ，$a$ 是 A 中由赋值 $>\alpha$ 的元素组成的理想，C 是环 A/a。那么 $\text{Spec(C)}$ 只剩一点 $p$ ；对 C 中所有 $x \neq 0$ ，有 $px \neq 0$ ，但对所有 $\lambda \in p$ ，存在 C 中的 $y \neq 0$ 使 $\lambda y = 0$ 。特别地，$\text{Ass(C)} = \varnothing$ ，尽管 $\text{Supp(C)} = \text{Spec(C)} = \{\mathfrak{p}\}$ 。 *

## 解答

在 $C$ 中非零元的赋值有良定义，属于 $[0,\alpha)\cap\mathbb Q$，因为改代表只加赋值 $>\alpha$ 的项。赋值零的元可逆，正赋值元某次幂赋值超过 $\alpha$，从而幂零。因此由正赋值元组成的极大理想 $\mathfrak p$ 是唯一素理想。若 $0\ne x$ 的值为 $r$，取有理数 $0<s<\alpha-r$，则 $T^s x$ 非零且在 $\mathfrak p x$ 内；故 $\mathfrak p$ 不零化任何非零元。反之若 $0\ne\lambda\in\mathfrak p$ 值为 $t>0$，选有理数 $\max(0,\alpha-t)<u<\alpha$，则非零元 $T^u$ 被 $\lambda$ 零化，$\lambda=0$ 时任意非零元即可。因此唯一素理想并非伴随素理想，而正则模的支撑为全谱。

---
