## 题面

**第 22 题** ¶

(a) 设 $\Gamma$ 为格序加法群，A 为 $\Gamma$ 在域 $k$ 上的代数；A 是整环（代数第二章 §11 第 4 节命题 8）。A 中每个 $x \neq 0$ 都能唯一写成 $x = \sum_{i=1}^{n} \alpha_i e^{\nu_i}$，其中 $\nu_i$ 是 $\Gamma$ 中彼此不同的元素，$e^{\nu_i}$ 是 A 在 $k$ 上的典范基中相应的元素，而 $\alpha_i$ 是 $\neq 0$ 的 $k$ 中元素。记 $\phi(x) = \inf(\nu_1, \ldots, \nu_n)$ 于 $\Gamma$ 中；证明 $\phi(x + y) \geqslant \inf(\phi(x), \phi(y))$，若 $x, y$ 以及 $x + y$ 在 A 中均为 $\neq 0$，且 $\phi(xy) = \phi(x) + \phi(y)$ 若 $xy \neq 0$ 在 A 中成立。（为证明第二个断言，先建立下述引理：给定有限族 $(\xi_j)$（其元素属于 $\Gamma$），要使 $\inf_{i} (\xi_j) = 0$，充要条件是：对所有 $\eta > 0$ 的 $\Gamma$ 中元素，都存在一个指标 $j$ 和一个元素 $\zeta \in \Gamma$，使得 $0 < \zeta \leqslant \eta$ 且 $\inf(\xi_j, \zeta) = 0$。应用此引理，将其归约到 $\phi(x) = \phi(y) = 0$ 的情形。）

**(b)** 由 (a) 推出，若 $\mathbf{K}$ 是 $\mathbf{A},\phi$ 的分式域，则该映射可延拓为从 $\mathbf{K}^*$ 到 $\Gamma$ 的同态（仍记为 $\phi$），使得

$$
\phi (x + y) \geqslant \inf (\phi (x), \phi (y))
$$

若 $x, y$ 以及 $x + y$ 都是 $\neq 0$ 的 $\mathbf{K}$ 中元素，则由此推出，若 $\mathbf{B}$ 是由 $x \in \mathbf{K}$ 所成且满足 $x = 0$ 或 $\phi(x) \geqslant 0$ 的集合，则 $\mathbf{B}$ 是一个分式域为 $\mathbf{K}$ 的整环，并且若 $\mathbf{U}$ 是 $\mathbf{B}$ 的可逆元群，则 $\mathbf{K}^*/\mathbf{U}$ 同构于 $\Gamma$（特别地，$\mathbf{B}$ 是伪 Bézout 整环）。导出一个不是完全整闭的伪 Bézout 整环的例子，一个不是伪主理想整环的完全整闭伪 Bézout 整环的例子（参见

代数第六章 § 1 习题 31) * 以及一个不是因子分解整环的伪主理想整环。 *

\* (c) 由 (b) 导出一个整环的例子，它是一个右定向的因子分解子整环族的并，完全整闭但不是伪 Bézout 整环。（令 $\theta$ 为无理数，位于 [0, 1] 中；对每个整数 $j$，令 $q_j$ 为满足 $q_j / 2^j < \theta$ 的最大整数。对所有 $j$，在乘积群 $\mathbf{Q} \times \mathbf{Q}$ 上定义格序群结构：取 $(\mathrm{G}_j)_+$ 作为该群中 $\geqslant 0$ 的元素集，其元素为有序对 $(\xi, \eta)$，满足 $\xi \geqslant 0$ 且 $0 \leqslant \eta \leqslant (q_j 2^{-j}) \xi$。*

## 解答

---
