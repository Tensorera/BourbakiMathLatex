## 题面

在本节习题中，除非另有说明，G 表示赋有左哈尔测度的局部紧拓扑群，该测度记为 $\mu$。

令 Z 为 G 的中心 C 的子群，且 C/Z 是紧的；令 $\nu$ 为 G/Z 上的哈尔测度。令 $\pi$ 为 G 在复希尔伯特空间 E 中的不可约酉表示。假设 $\pi$ 模中心平方可积。令 $u \in \mathcal{L}(\mathrm{E})$ 为核型自同态（IV, 第 169 页定义 4）。

**a)** 对 E 中的每个 $x$ 和 $y$，函数

$$
g \mapsto \langle x | \pi (g) u \pi (g ^ {- 1}) y \rangle
$$

属于 $\mathcal{F}(\mathrm{G / Z})$。

**b)** 对 E 中的每个 $x$ 和 $y$，有

$$
\int_ {\mathrm{G} / \mathrm{Z}} \langle x \mid \pi (g) u \pi (g ^ {- 1}) y \rangle d \nu (g) = \frac {1}{c _ {\mathrm{Z}} (\pi)} \langle x \mid y \rangle \operatorname{Tr} (u).
$$

## 解答

**(a)** 因中心元由标量作用，$\pi(g)u\pi(g^{-1})$ 对替换 $g$ 为 $gz$（$z\in Z$）不变，故各矩阵系数下降到 $G/Z$。实际上下降后的函数连续且可积。先取秩一算子 $u(v)=a\langle b,v\rangle$，则被积函数为
$$
\langle x,\pi(g)a\rangle\,
\overline{\langle y,\pi(g)b\rangle}.
$$
两因子的模都平方可积，且 Cauchy–Schwarz 与形式次数的正交关系给出其乘积的 $L^1$ 范数不超过 $c_Z(\pi)^{-1}\|x\|\|y\|\|a\|\|b\|$。

**(b)** 对这个秩一算子，同一正交关系给积分值为 $c_Z(\pi)^{-1}\langle x,y\rangle\langle b,a\rangle$，而 $\operatorname{Tr}u=\langle b,a\rangle$。对一般核型 $u$，写成秩一算子 $\theta_{a_j,b_j}$ 的和，使 $\sum_j\|a_j\|\|b_j\|<\infty$。算子范数收敛给对应系数的一致收敛，上述 $L^1$ 界又使积分可逐项取；迹同样逐项相加。故得到所求公式。

---
