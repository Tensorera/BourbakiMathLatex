## 题面

设 $\mathrm{T}, \mathrm{T}'$ 是两个局部紧空间，$\mu$ 是 $\mathrm{T}$ 上的一个正测度，$\mu'$ 是 $\mathrm{T}'$ 上的一个正测度。在乘积空间 $\mathrm{X} = \mathrm{T} \times \mathrm{T}'$ 上，置 $\lambda_t = \varepsilon_t \otimes \mu'$ 、$\lambda_{t'}' = \mu \otimes \varepsilon_{t'}$ （对 $t \in \mathrm{T}$ 、$t' \in \mathrm{T}'$ ）。映射 $t \mapsto \lambda_t$ （相应地，$t' \mapsto \lambda_{t'}'$ ）——$\mathrm{T}$ （相应地，$\mathrm{T}'$ ）到 $\mathcal{M}(\mathrm{X})$ 中的映射——是淡连续且 $\mu$ -适宜的（相应地，$\mu'$ -适宜的），且

$$
\nu = \mu \otimes \mu^ {\prime} = \int \lambda_ {t} d \mu (t) = \int \lambda_ {t ^ {\prime}} ^ {\prime} d \mu^ {\prime} (t ^ {\prime})
$$

（Ch. III, §4, No. 1；参见 §8）。取 T 为 R 的区间 [0,1]，取 $\mu$ 为 Lebesgue 测度，取 T′ 为赋以离散拓扑的区间 [0,1]，并取 $\mu'$ 为 T′ 上由每点质量 +1 定义的测度。设 $f$ 是 X 的“对角线”（由点 $(t,t)$ （其中 $t$ 取遍 [0,1]）组成之集）的特征函数。证明 $f$ 是上半连续的，且

$$
1 = \int^ {*} d \mu (t) \int^ {*} f (x) d \lambda_ {t} (x) <   \int^ {*} f (x) d \nu (x) = + \infty
$$

以及

$$
0 = \int^ {\bullet} f (x) d \nu (x) <   \int^ {\bullet} d \mu (t) \int^ {\bullet} f (x) d \lambda_ {t} (x) = 1.
$$

## 解答

---
