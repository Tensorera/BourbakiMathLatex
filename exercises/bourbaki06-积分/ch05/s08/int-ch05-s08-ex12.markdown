## 题面

设 $\mathrm{T}_i$（$1 \leqslant i \leqslant n$）为 $n$ 个局部紧空间，$\mu_i$ 为 $\mathrm{T}_i$ 上的正测度（$1 \leqslant i \leqslant n$）。对每个指标 $i$，用 $\mathrm{E}_i$ 表示乘积 $\prod_{j \neq i} \mathrm{T}_j$；设 $f_i$

为函数 $\geqslant 0$（在 $\mathrm{T} = \prod_{i=1}^{n} \mathrm{T}_i$ 上），关于 $\mu = \bigotimes_{i=1}^{n} \mu_i$ 可测且不依赖

于 $t_{i}$；证明：若对 $1 \leqslant k \leqslant n$，函数 $f_{k}^{n-1}$ 关于测度 $\mu_{1} \otimes \cdots \otimes \mu_{k-1} \otimes \mu_{k+1} \otimes \cdots \otimes \mu_{n}$ 可积，则 $f_{1}f_{2} \cdots f_{n}$ 是 $\mu$ -可积的，且

$$
\int f _ {1} f _ {2} \dots f _ {n} d \mu_ {1} d \mu_ {2} \dots d \mu_ {n} \leqslant \left(\prod_ {k = 1} ^ {n} \mathrm{J} _ {k}\right) ^ {1 / (n - 1)}
$$

其中，对每个指标 k，令 $J_{k}=\int f_{k}^{n-1}d\mu_{1}\cdots d\mu_{k-1}d\mu_{k+1}\cdots d\mu_{n}$（对 n 作归纳，应用 Lebesgue--Fubini 定理与 Hölder 不等式）。

由此推出：若 A 是 T 的 $\mu$ -可测子集，$A_{i}$ 是它在 $E_{i}$ 上的投影，且 $A_{i}$ 可积并具有测度 $m_{i}$（关于测度 $\bigotimes_{j\neq i}\mu_{j}$，在 $E_{i}$ 上），则 A 是

$\mu$ -可积的，且

$$
\mu (\mathrm{A}) \leqslant (m _ {1} m _ {2} \dots m _ {n}) ^ {1 / (n - 1)}.
$$

考察这两个不等式中取等号的情形。

推广到下述情形：不考察 $n$ 个由 $n - 1$ 个 $\mathrm{T}_i$ 作成的乘积，而是考察 $\binom{n}{p}$ 个由 $p$ 个 $\mathrm{T}_i$ 作成的乘积，并且在 $\mathrm{T}$ 上积分 $\binom{n}{p}$ 个函数 $\geqslant 0$ 的乘积，其中每个函数只依赖 $p$ 个变量 $t_i$。例如，若 $\mathrm{F}_{ij} = \mathrm{T}_i \times \mathrm{T}_j (i < j)$ 且 $f_{ij}$ 只依赖变量 $t_i$ 与 $t_j$，证明

$$
\int \left(\prod_ {i <   j} f _ {i j}\right) d \mu_ {1} d \mu_ {2} \dots d \mu_ {n} \leqslant \left(\prod_ {i <   j} \int f _ {i j} ^ {n - 1} d \mu_ {i} d \mu_ {j}\right) ^ {1 / (n - 1)}.
$$

## 解答

---
