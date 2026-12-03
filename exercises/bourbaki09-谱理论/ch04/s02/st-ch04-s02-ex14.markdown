## 题面

除另有说明外，在本节的各习题中，E 表示一个复希尔伯特空间。

设 X 是局部紧空间，$\mu$ 是 X 上的正有界测度且 $\mu(\mathrm{X}) = 1$ ，并设 $f: X \to X$ 是 $\mu$-可测映射且满足 $f(\mu) = \mu$ 。我们用 $u_{f}$ 表示 $\mathrm{L}_{\mathbf{C}}^{2}(\mathrm{X}, \mu)$ 的由 $\varphi \mapsto f \circ \varphi$ 定义的酉自同态（参见 I, p. 190 的习题 16）。对每个 $n \in N$，我们记 $f^{n} = f^{\circ n}$ （$n$ 次复合），并且对 X 的每个子集 A，记 $f^{-n}(\mathrm{A}) = g^{-1}(\mathrm{A})$ ，其中 $g = f^{n}$ 。

我们称 $f$ 关于 $\mu$ 是弱混合的，如果对 X 的所有 $\mu$-可测子集 A 与 B，我们有

$$
\lim _ {N \rightarrow + \infty} \frac {1}{N} \sum_ {n = 0} ^ {N} | \mu (A \cap f ^ {- n} (B) - \mu (A) \mu (B) | = 0.
$$

**a)** 下列条件等价：

**(i)** 映射 f 关于 $\mu$ 是弱混合的；

**(ii)** 对所有 $\varphi_{1},\varphi_{2} \in \mathrm{L}_{\mathbf{C}}^{2}(\mathrm{X}, \mu)$ ，我们有

$$
\lim _ {N \to + \infty} \frac {1}{N} \sum_ {n = 0} ^ {N} | \langle \varphi_ {1} | u _ {f} ^ {n} (\varphi_ {2}) \rangle - \langle 1 | \varphi_ {2} \rangle \langle \varphi_ {1} | 1 \rangle | = 0;
$$

**(iii)** 映射 $f \times f: X \times X \to X \times X$ 是 $(\mu \otimes \mu)$ -遍历的（参见 I, p. 190 的习题 16）；

**(iv)** 相应于特征值 1 的特征空间的维数为 1，且对每个 $\lambda \in \mathbf{C} - \{1\}$ ，$u_{f}$ 相应于 $\lambda$ 的特征空间化为 0。

（为证明 (iii) 蕴含 (i)，利用 II, p. 300 的习题 64。）

**b)** 考虑 I, p. 190 习题 16 中 e) 部分的例子。映射 f 关于 $\mu$ 是弱混合的。

**c)** 考虑 I, p. 190 习题 16 中问题 f) 的例子。映射 f 关于 $\mu$ 不是弱混合的。

## 解答

记 $T\varphi=\varphi\circ f$，这是等距算子；若 $f$ 模零可逆，才可直接称为酉。以下证明仅需等距性。减去常数后设 $H=L^2_0(\mu)$，$S=T|_H$。

a) 用指标函数给出 (i) 与 (ii) 的一个方向，另一方向由线性组合、简单函数稠密以及 $\|T^n\|\le1$ 的统一误差界得到。由于各相关系数有固定上界，绝对值的 Cesàro 均值趋零等价于平方的均值趋零（另一个方向用 Cauchy–Schwarz）。应用本节习题 5，后者恰要求 $S$ 没有单位圆特征值。等距算子的任何特征值必在单位圆上。因此这又等价于 (iv)。

在 $L^2(\mu\otimes\mu)\simeq L^2(\mu)\otimes L^2(\mu)$ 上，乘积系统作用为 $T\otimes T$。以实函数共轭把第二因子等同到共轭空间，在 $H\otimes\overline H$ 上可用习题 5 的证明：不动向量对应满足 $SXS^*=X$ 的 Hilbert–Schmidt 算子，所以其存在恰当 $S$ 有单位圆特征值。两个只含一份 $H$ 的交叉项的不动性也需要 $S$ 有特征值 1。于是乘积系统只以常数为不动向量恰当 (iv)，这等价于 (iii)，因为非平凡不变函数的实部或虚部给出非平凡不变水平集。

b) Bernoulli 移位中，两个只依赖有限多个坐标的柱集，一个在足够远的移位后与另一个依赖不相交坐标，故独立。指标函数可在 $L^2$ 近似为有限坐标的函数，因此所有相关差趋零，特别弱混合。

c) 圆群转动 $x\mapsto x+a$ 下，$e^{2\pi i x}$ 是非恒定特征函数，特征值 $e^{2\pi i a}$。由 (iv) 不弱混合。

---
