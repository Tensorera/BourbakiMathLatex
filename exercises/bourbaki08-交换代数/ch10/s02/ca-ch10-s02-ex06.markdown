## 题面

**第 6 题**

我们保留上一习题的假设；对每个使 N/xN 具有有限长度的有限生成 A-模 N，用 $\chi(\mathbf{x},\mathbf{N})$ 表示整数 $\chi(\mathbf{K}_{\bullet}(\mathbf{x},\mathbf{N}))$ 。

**a)** 对每个子模 $M'$ （属于 $M$ ），有 $\chi(\mathbf{x}, M) = \chi(\mathbf{x}, M') + \chi(\mathbf{x}, M/M')$ 。

**b)** 若 $x_{1}\mathrm{M} = 0$，证明 $\chi (\mathbf{x},\mathrm{M})$ 为零。

**c)** 用 $\mathbf{x}'$ 表示序列 $(x_2,\ldots ,x_n)$；证明等式

$$
\chi (\mathbf {x}, \mathrm{M}) = \chi (\mathbf {x} ^ {\prime}, \mathrm{M} / x _ {1} \mathrm{M}) - \chi (\mathbf {x} ^ {\prime}, \operatorname{Ker} (x _ {1}) _ {\mathrm{M}})
$$

（利用 A, X, 第 207 页，习题 8）。

**d)** 对 $1 \leqslant i \leqslant n$ ，用 $\mathrm{K}_i$ 表示以 $x_i$ 为比的乘法映射（在 $\mathrm{M}/(x_1\mathrm{M} + \ldots + x_{i-1}\mathrm{M})$ 中的）的核。证明等式

$$
\lg (\mathrm{M} / \mathfrak {x} \mathrm{M}) - \chi (\mathbf {x}, \mathrm{M}) = \sum_ {i = 1} ^ {n} \chi ((x _ {i + 1}, \dots , x _ {n}), \mathrm{K} _ {i}).
$$

**e)** 设 $p_1, \ldots, p_n$ 为 $> 1$ 的整数，$\mathbf{x}^{\mathbf{p}}$ 为序列 $(x_{1}^{p_1}, \ldots, x_n^{p_n})$ 。证明等式 $\chi(\mathbf{x}^{\mathbf{p}}, \mathrm{M}) = p_1 \ldots p_n \chi(\mathbf{x}, \mathrm{M})$ （先处理 $n = 1$ 的情形，然后利用 A, X, 第 157 页，推论 2 化为这一情形）。

## 解答

**a)** Koszul 项是有限自由张量所得，短正合列给长同调列。支撑都在有限余长的参数零点，故各同调有限长度，长列的交替长度相加得答案。

**b)** 若 $x_1$ 作用为零，$K(\mathbf x,M)$ 是 $K(\mathbf x',M)$ 及其移位的直和，Euler 特征互相抵消。$M/\mathfrak xM$ 的有限长度正好保证尾部也有有限长度同调。

**c)** 用两级复形 $K(x_1,M)$ 的同调 $M/x_1M$ 和 $0:_M x_1$。与尾 Koszul 复形双分次计算，第二页只有这两行，全部有有限长度。Euler 特征在谱序列逐页保持，故为两行 Euler 特征之差。

**d)** 依次用 c) 于尾序列，保留各零阶商，最后只余 $M/\mathfrak xM$；被减去的项正是各 $\chi((x_{i+1},\ldots,x_n),K_i)$。

**e)** 对连续两次乘法 $x_1^a,x_1^b$，核与余核的正合列为
$$
0\to\ker x_1^a\to\ker x_1^{a+b}\to\ker x_1^b
\to\operatorname{coker}x_1^a\to
\operatorname{coker}x_1^{a+b}\to\operatorname{coker}x_1^b\to0.
$$
这些模的支撑在 $V(x_1)\cap\operatorname{Supp}M$，故对尾序列都可计算有限长度 Euler 特征。由 a)、c) 得 $\chi((x_1^{a+b},\mathbf x'),M)$ 是两次的和。对单指数递推，再逐坐标使用（Koszul 在换序下同构），得乘积公式。

---
