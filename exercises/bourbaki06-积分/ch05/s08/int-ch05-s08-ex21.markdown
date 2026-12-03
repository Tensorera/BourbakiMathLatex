## 题面

用 $\lambda$ 表示 $\mathbf{R}^n$ 上的 Lebesgue 测度。

**a)** 设 $\mathbf{C}_0$ 为 $\mathbf{R}^n$ 中的一个立方体（GT, VI, §1, No. 1），$u$ 为 $\mathbf{C}_0$ 上（关于 $\lambda$）可积的数值函数。设 $s$ 为满足下式的实数

$$
s \geqslant \frac {1}{\lambda (\mathrm{C} _ {0})} \int_ {\mathrm{C} _ {0}} | u | d \lambda .
$$

证明存在开立方体的一个序列 $(\mathrm{I}_k)$（含于 $\mathbf{C}_0$），两两不交，且满足以下条件：

$1^{\circ}\left|u(x)\right|\leqslant s$ 在集合 $\mathrm{C_0 - }\bigcup_{k}\mathrm{I}_k;$ 中几乎处处成立；

$2^{\circ}$ 若令

$$
u _ {k} = \frac {1}{\lambda (\mathrm{I} _ {k})} \int_ {\mathrm{I} _ {k}} | u (x) | d \lambda (x),
$$

则 $u_{k} \leqslant 2^{n}s$ 对所有 $k$ 成立；

$$
3 ^ {\circ} \sum_ {k} \lambda (I _ {k}) \leqslant \frac {1}{s} \int_ {C _ {0}} | u (x) | d \lambda (x).
$$

（把 $C_{0}$ 的每个投影分成两个相等的区间，在 $2^{n}$ 个两两不交的开立方体中选出立方体 $I_{1i}$，使相应的“平均值”$u_{1i}$ 都 $\geqslant s$，并利用 s 的取法证明 $u_{1i} \leqslant 2^{n}s$。类似地，把第一次分割中每个立方体分解成 $2^{n}$ 个立方体，但诸 $I_{1i}$ 中的立方体除外，这样得到第二个有限的立方体族 $I_{2i}$，它们是在所得到的全部新立方体中选出的、使相应平均值 $u_{2i}$ $\leqslant s$ 的那些立方体。如此递归地继续下去。为验证条件 $1^{\circ}$，用反证法，注意子集 $B_{m}$——它由 $C_{0} - \bigcup_{k} I_{k}$ 中使 $|u(x)| \geqslant s + 1/m$ 的点组成——除去一个可忽略集外，是开集的递减序列 $(\mathrm{U}_r)$ 之交，其中 $\mathrm{U}_r$ 是第 $r$ 次分割中不属于诸 $\mathrm{I}_k$ 且包含 $\mathrm{B}_m$ 中一点的那些立方体之并。

**b)** 设 $\mathcal{F}$ 为可积数值函数 $u$（定义在 $C_0$ 上）所成的、具有下述性质的集：对每个立方体 $C \subset C_0$，若 $m_C(u)$ 是平均值

$$
\frac {1}{\lambda (\mathrm{C})} \int_ {\mathrm{C}} u (x) d \lambda (x),
$$

则 $\int_{\mathbb{C}} |u(x) - m_{\mathbb{C}}(u)| d\lambda(x) \leqslant \lambda(\mathbb{C})$；若 $u \in \mathcal{F}$，则 $u - c$（对每个实数 $c$）亦然。对每个函数 $u \in \mathcal{F}$、每个数 $\sigma > 0$ 与每个立方体 $\mathbb{C} \subset \mathbb{C}_0$，用 $\mathrm{S}(\sigma, u, \mathbb{C})$ 表示 $x \in \mathbb{C}$ 中使 $|u(x) - m_{\mathbb{C}}(u)| \geqslant \sigma$ 的点所成之集。最后，用 $\mathrm{G}(\sigma)$ 表示使

$$
\lambda \bigl (\mathrm{S} (\sigma , u, \mathrm{C}) \bigr) \leqslant \mathrm{G} (\sigma) \int_ {\mathrm{C}} | u (x) - m _ {\mathrm{C}} (u) | d \lambda (x)
$$

（当 $u$ 跑遍 $\mathcal{F}$、$C$ 跑遍含于 $C_0$ 的立方体全体时）成立的最小数；有 $G(\sigma) \leqslant 1 / \sigma$。证明：若 $\sigma / 2^n > s \geqslant 1$，则

$$
\mathrm{G} (\sigma) \leqslant \frac {1}{s} \mathrm{G} (\sigma - 2 ^ {n} s).
$$

（只需证明：对某个 $u \in \mathcal{F}$，有

$$
\lambda \left(\mathrm{S} (\sigma , u, \mathrm{C} _ {0})\right) \leqslant \frac {1}{s} \mathrm{G} (\sigma - 2 ^ {n} s) \int_ {\mathrm{C} _ {0}} | u (x) - m _ {\mathrm{C} _ {0}} (u) | d \lambda (x),
$$

并且为简单起见可设 $m_{\mathrm{C}_0}(u) = 0$。然后利用把 $\mathrm{C}_0$ 分解为诸立方体 $\mathrm{I}_k$ 之并以及一个使 $|u(x)| \leqslant s$ 几乎处处成立的集合的分解，注意：若 $x \in \mathrm{I}_k$ 属于 $\mathrm{S}(\sigma, u, \mathrm{C}_0)$，则 $|u(x) - m_{\mathrm{I}_k}(u)| \geqslant \sigma - 2^n s$，从而

$$
\lambda \left(\mathrm{I} _ {k} \cap \mathrm{S} (\sigma , u, \mathrm{C} _ {0})\right) \leqslant \mathrm{G} (\sigma - 2 ^ {n} s) \int_ {\mathrm{I} _ {k}} | u (x) - m _ {\mathrm{I} _ {k}} (u) | d \lambda (x). \Big)
$$

**c)** 由 $b$ 推出：存在两个常数 $B, b$，只依赖于 $n$，使得对每个函数 $u \in \mathcal{F}$ 与每个数 $\sigma > 0$，有 $\lambda(\mathrm{S}(\sigma, u, \mathrm{C}_0)) \leqslant \mathrm{Be}^{-b\sigma}\lambda(\mathrm{C}_0)$。（取 $s = e$（在 $b$ 中）。）

## 解答

---
