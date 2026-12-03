## 题面

设 $(a_{ij})_{(i,j)\in\mathbb{I}\times\mathbb{I}}$ 是一个可数无穷的复数二重族。假设存在两个数 $\beta > 0$、$\gamma > 0$，以及一个由 > 0 的数组成的族 $(p_i)_{i\in\mathbb{I}}$，满足关系式

$$
\sum_ {i} p _ {i} | a _ {i j} | \leqslant \beta p _ {j}, \quad \sum_ {j} | a _ {i j} | p _ {j} \leqslant \gamma p _ {i}\tag{*}
$$

对所有 $i, j$（属于 $\mathbb{I}$）成立。
**a)** 证明存在一个连续自同态 $u$（$\ell_{\mathbf{C}}^2 (\mathrm{I})$ 上的），其范数 $\leqslant (\beta \gamma)^{1 / 2}$，使得对所有 $x = (x_{i})_{i\in \mathbf{I}}$（属于 $\ell_{\mathbf{C}}^2 (\mathrm{I})$），有 $u(x) = y$，其中 $y = (y_{i})$ 由 $y_{i} = \sum_{j}a_{ij}x_{j}$ 给出（对 $x = (x_{i})$ 与 $y = (y_{i})$（$\mathbf{C}^{(\mathbb{I})}$ 中的），置 $v_{ij} = |x_i| (p_j|a_{ij}| / p_i)^{1 / 2}$、$w_{ij} = |y_j|(p_i|a_{ij}| / p_j)^{1 / 2}$，并给出 $\sum_{i,j}v_{ij}w_{ij}$ 的一个上界）。

**b)** 取 I 为所有整数 $\geqslant 1$ 组成的集，并设 $a_{ij} = (i + j)^{-1}$。证明当 $p_i = i^{-1/2}$ 且 $\beta = \gamma = \pi$ 时条件 (*) 被满足（这些是可能取到的最佳常数）（把 (*) 中的级数与一个积分相比较）。以类似的方式处理 I = N 且 $a_{ij} = (i + j + 1)^{-1}$ 的情形（「Hilbert 矩阵」）。

\* **c)** 设 $\mathcal{H} = \mathrm{H}^2 (\mathbf{D})$ 是 Hardy 空间，它由所有满足下列条件的函数 $f(z) = \sum_{n=0}^{\infty} a_n z^n$ 组成：在开圆盘 $\mathbf{D}:|z| < 1$ 中解析，且 $\| f\|^2 = \sum_n |a_n|^2 < +\infty$；于是 $\| f\|$ 是 $\mathcal{H}$ 上的一个范数，对于它 $\mathcal{H}$ 同构于 $\ell_{\mathbf{C}}^2 (\mathbf{N})$。给定两个函数 $f, g$（属于 $\mathcal{H}$），证明函数 $t \mapsto f(t) g(t)$（实变量 $t$ 的）在 $[0,1]$ 上关于 Lebesgue 测度可积，且公式 $\mathbf{B}(f,g) = \int_0^1 f(t) g(t) dt$ 在 $\mathcal{H} \times \mathcal{H}$ 上定义一个连续双线性型（考察 $\mathbf{B}(f,f) = \int_0^1 f(t)^2 dt$，其中函数 $f \in \mathcal{H}$ 形如 $f(z) = \sum_{n=0}^{\mathbf{N}} a_n z^n$，且 $a_n \geqslant 0$（对 $0 \leqslant n \leqslant \mathbf{N}$）；用 Cauchy 定理建立关系式

$$
\int_ {- 1} ^ {1} f (t) ^ {2} d t = - i \int_ {0} ^ {\pi} f (e ^ {i \theta}) ^ {2} e ^ {i \theta} d \theta
$$

由此得到 $\mathbf{B}(f, f) \leqslant \frac{1}{2} \int_{-\pi}^{\pi} |f(e^{i\theta})|^2 d\theta = \pi \| f\|^2$。用这一方法，得到 $b$ ) 的结果：Hilbert 矩阵定义了一个范数 $\leqslant \pi$ 的自同态（在希尔伯特空间 $\ell_{\mathbf{C}}^2(\mathbf{N})$ 上）。*

## 解答

---
