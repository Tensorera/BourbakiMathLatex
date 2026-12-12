## 题面

设 $(\mathbf{X}_i)_{1\leqslant i\leqslant n}$ 是紧空间的有限族，$\mathbf{X} = \prod_{i=1}^{n}\mathbf{X}_i$ 是它们的乘积，且对每个指标 $i$ ，设 $\mathbf{F}_i$ 是 $\mathbf{X}_i$ 的闭子集。证明 $\mathbf{X}$ 上在每个集 $\mathbf{F}_i\times \prod_{j\neq i}\mathbf{X}_j$ ( $1\leqslant i\leqslant n$ )的并上取值为零的连续实值函数，都可用形如

$$
(x _ {1}, \dots , x _ {n}) \rightarrow u _ {1} (x _ {1}) \dots u _ {n} (x _ {n}),
$$

的函数的有限和一致逼近，其中 $u_{i}$ 是 $\mathbf{X}_i$ 上在 $\mathbf{F}_i$ 上取值为零的连续实值函数（ $1 \leqslant i \leqslant n$ ）。

## 解答

若某 \(F_i=X_i\)，则待逼近函数为零，可直接取零近似。其余情形，将每个非空 \(F_i\) 在紧豪斯多夫 \(X_i\) 中塌为一点 \(a_i\)，得到紧豪斯多夫商 \(Y_i\)，空的 \(F_i\) 则取 \(Y_i=X_i\)。乘积商映射 \(q:\prod_i X_i\to\prod_i Y_i\) 是紧到豪斯多夫的满射，故为商映射。待逼近函数在其每个纤维恒定，因为非平凡纤维中有一坐标属于某个 \(F_i\)，此时函数为零。因此它下沉为 \(F\in C(\prod_iY_i;\mathbf R)\)，且当某个有 \(a_i\) 的坐标为 \(a_i\) 时 \(F=0\)。

在 \(\prod_iY_i\) 上，连续分离变量乘积的有限和为含常数且分离点的实代数，故一致稠密。对每个存在 \(a_i\) 的坐标，定义
\[
 (P_i h)(y)=h(y)-h(y_1,\ldots,a_i,\ldots,y_n).
\]
这些算子交换，范数至多 \(2\)，并固定 \(F\)。对普通分离变量近似应用所有 \(P_i\) 的复合，仍可任意逼近 \(F\)。此复合将每个乘积项的相应因子变成 \(u_i-u_i(a_i)\)，使其在 \(a_i\) 为零。拉回到各 \(X_i\) 即得要求的近似。

---
