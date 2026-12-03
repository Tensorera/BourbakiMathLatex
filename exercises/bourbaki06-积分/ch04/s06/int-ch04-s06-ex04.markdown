## 题面

设 $\varphi(t_1, t_2, \ldots, t_n)$ 是满足第一章命题 1 中条件的有限数值函数。证明：若 $f_1, f_2, \ldots, f_n$ 是 $n$ 个有限数值函数，均为正的、可积且非可忽略，则函数 $\varphi(f_1, f_2, \ldots, f_n)$ 可积，且

$$
\int \varphi (f _ {1}, f _ {2}, \dots , f _ {n}) d \mu \leqslant \varphi (\int f _ {1} d \mu , \int f _ {2} d \mu , \dots , \int f _ {n} d \mu).
$$

此外，为使

$$
\int \varphi (f _ {1}, \dots , f _ {n}) d \mu = \varphi (\int f _ {1} d \mu , \dots , \int f _ {n} d \mu),
$$

必要且充分的是：对几乎每个 $x \in X$，$\mathbf{R}^n$ 中坐标为 $\xi_i = f_i(x) / \varphi(f_1(x), \ldots, f_n(x))$ 的点属于坐标为下式的点关于 $K$ 的面

$$
\alpha_ {i} = (\int f _ {i} d \mu) / (\int \varphi (f _ {1}, \dots , f _ {n}) d \mu)
$$

（如习题 2 那样论证）。特别地，设 $p$ 与 $q$ 是两个共轭指数，满足 $1 < p < +\infty$：

$1^{\circ}$ 为使两个正数值函数 $f \in \mathcal{L}^{p}$、$g \in \mathcal{L}^{q}$ 满足 $\int fg d\mu = N_{p}(f)N_{q}(g)$，必要且充分的是存在两个不全为零的数 $\alpha, \beta$，使得 $\alpha(f(x))^{p} = \beta(g(x))^{q}$ 几乎处处成立；

$2^{\circ}$ 为使两个正数值函数 $f \in \mathcal{L}^{p}$、$g \in \mathcal{L}^{p}$ 满足 $\mathrm{N}_{p}(f + g) = \mathrm{N}_{p}(f) + \mathrm{N}_{p}(g)$，必要且充分的是存在两个不全为零的数 $\alpha, \beta$，使得 $\alpha f(x) = \beta g(x)$ 几乎处处成立。

## 解答

---
