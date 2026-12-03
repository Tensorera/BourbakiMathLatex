## 题面

设 $u \in \mathbf{A}[(\mathbf{X}_i)_{i \in I}]$ ， $r$ 为整数 $\geqslant 0$ ，并假设在 $\mathbf{A}$ 中，对每个 $n > 0$ ，关系 $n\xi = 0$ 蕴含 $\xi = 0$ 。如果我们有关系

$$
\sum_ {i \in I} \left(\mathrm{D} _ {i} u\right) (\mathbf {X}) \mathbf {X} _ {i} = r u (\mathbf {X}),
$$

则 $u$ 是 $r$ 次齐次的。

## 解答

对单项式 $X^\alpha$，算子 $D_i$ 后乘 $X_i$ 得 $\alpha_i X^\alpha$。因此 $\sum_i X_i D_i$ 在次数为 $d$ 的齐次分量上等于乘以 $d$，而每个多项式只涉及有限多个变量和次数，和式有意义。将 $u=\sum_d u_d$ 分解成齐次分量，题中的等式逐次给出 $(d-r)u_d=0$。若 $d\ne r$，对该分量的每个系数用 $A$ 无非零整数挠元的假设，得到 $u_d=0$。故 $u=u_r$ 为 $r$ 次齐次。

---
