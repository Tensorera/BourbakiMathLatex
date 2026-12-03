## 题面

在有限维向量空间 E 上，设 $z = x_{1} \wedge x_{2} \wedge \cdots \wedge x_{p}$ 为一个纯p-向量 $\neq 0$ ；令 $v^{*}$ 为一个q-形式（ $q \leqslant p$ ) 且 $u^{*}$ 的任意一个元素 $\bigwedge(\mathrm{E}^{*})$ 。证明

$$
(u ^ {*} \wedge v ^ {*}) \lrcorner z = (- 1) ^ {q (q - 1) / 2} \sum_ {\mathrm{H}} \rho_ {\mathrm{H}, \mathrm{K}} \langle v ^ {*}, x _ {\mathrm{H}} \rangle (u ^ {*} \lrcorner x _ {\mathrm{K}})
$$

其中 H 遍历所有子集的集合 $[1, p]$ 具有q个元素，K是H在 $[1, p]$ 和 $x_{H}$ （相应地 $x_{K}$ )表示 $x_{i}$ 的集合，使得 $i \in H$ （相应地 $i \in K$ ).

## 解答

$z\ne0$ 意味着 $x_1,\ldots,x_p$ 独立。对指标集 $H$，记 $x_H$ 为按递增顺序的外积，$K=[1,p]\setminus H$。由余积的 $(q,p-q)$ 齐次分量公式，
$$
c_{q,p-q}(z)=\sum_{|H|=q}\rho_{H,K}\,x_H\otimes x_K.
$$
本节的 $\theta_\wedge(v^*)$ 在 $q$ 次上的取值等于常规的行列式配对乘以 $(-1)^{q(q-1)/2}$（第 5 号公式 (30 bis)）。按第 9 号定义，用 $\theta_\wedge(v^*)$ 评价上式的第一因子，即得
$$
v^*\lrcorner z
=(-1)^{q(q-1)/2}
\sum_{|H|=q}\rho_{H,K}\langle v^*,x_H\rangle x_K.
$$
这里的 $\langle\cdot,\cdot\rangle$ 是常规外幂配对。由于该缩并是 $\bigwedge E^*$ 的左作用，
$$
(u^*\wedge v^*)\lrcorner z=u^*\lrcorner(v^*\lrcorner z).
$$
对展开式逐项应用 $u^*$，就得到题式。$u^*$ 非齐次时按各次数线性相加，其中次数大于 $p-q$ 的项自动为零。

---
