## 题面

我们假设第 3 小节的诸条件成立，此外 A 等于 K 或 K(i)。把习题 17 至 19 的结果应用于 Φ 到 p 次外幂的扩张（§ 1 第 9 小节）以及所考虑的自同态或矩阵的 p 次外幂。特别地，证明：若 $\prod_{i=1}^{n}(X-\lambda_i)$ 与 $\prod_{i=1}^{n}(X-\rho_i^2)$ 分别是某个

E 的自同态 $u$ 与自同态 $u^*u$ 的特征多项式的线性因式分解，且若假设 $|\lambda_i| \geqslant |\lambda_{i+1}|$ 与 $\rho_i \geqslant \rho_{i+1} \geqslant 0$（$1 \leqslant i \leqslant n-1$），则有

$$
\mid \lambda_ {1} \lambda_ {2} \dots \lambda_ {h} \mid \leqslant \rho_ {1} \rho_ {2} \dots \rho_ {h}
$$

对 $1 \leqslant h \leqslant n - 1$ 成立，且有 $|\lambda_1\lambda_2 \ldots \lambda_n| = \rho_1\rho_2 \ldots \rho_n$。

## 解答

在标准正交基下，外幂基 $e_{i_1}\wedge\cdots\wedge e_{i_p}$ 仍为标准正交基，因为型的外幂用配对行列式定义。该定义也给出
$$
(\wedge^p u)^*=\wedge^p(u^*),\qquad
(\wedge^p u)^*\wedge^p u=\wedge^p(u^*u).
$$
所以习题 17 至 19 可逐一作用于这些外幂算子及其矩阵，矩阵条目成为原矩阵的相应子式。

对 $u$ 在必要时复化再三角化，$\wedge^p u$ 的特征值恰为 $\lambda_{i_1}\cdots\lambda_{i_p}$。对 $u^*u$ 则可直接正交对角化，得 $\wedge^p(u^*u)$ 的特征值为 $\rho_{i_1}^2\cdots\rho_{i_p}^2$。应用习题 17 的谱半径估计，最大绝对值的旧特征值乘积至多为最大奇异值乘积，即得前 $h$ 项不等式。$h=n$ 时外幂只有一维，或者直接由 $\det(u^*u)=|\det u|^2$，得到所有项乘积的等式。

---
