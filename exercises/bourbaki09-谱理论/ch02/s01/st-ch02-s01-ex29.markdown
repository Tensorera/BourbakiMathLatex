## 题面

在第 II 章的所有习题中，我们按照 II，第 236 页推论 3，把 $R^{n}$（相应地，$(\mathbf{R}/\mathbf{Z})^{n}$、$Z^{n}$）的对偶与 $R^{n}$（相应地，$Z^{n}$、$(\mathbf{R}/\mathbf{Z})^{n}$）等同。对 $R^{n}$ 中的 x 与 y，我们记 $x \cdot y = \sum_{i} x_{i} y_{i}$。我们置 T = R/Z，并给 T 赋以其实 Lie 群结构（LIE，III，第 105 页，命题 11）。我们常把函数 f 的 Fourier 变换记作 $\widehat{f}$。

对每个非零实数 t，我们记 $s(t) = t/|t|$，并置 $s(0) = 0$（符号函数）。

若 E 是一个拓扑向量空间，$(x_{h})_{h\in\mathbf{Z}}$ 是 E 的元素的一个族，我们称通项为 $x_{h}$ 的级数在 E 中对称收敛到 $x\in E$，如果序列 $(s_{n})_{n\geqslant1}$（由

$$
s _ {n} = \sum_ {- n \leqslant h \leqslant n} x _ {h}
$$

所定义）在 E 中收敛到 $x$。

局部紧拓扑空间 X 上的概率测度是总质量为 1 的正测度。我们用 $\mathcal{P}(\mathrm{X})$ 表示 X 上概率测度所成的集合。

除另有说明外，G 表示一个局部紧交换拓扑群。

设 $f\in \mathrm{L}^2 (\mathbf{R})$ 满足

$$
\int_ {\mathbf {R}} | f (x) | ^ {2} e ^ {x ^ {2}} d x \leqslant 1, \quad \int_ {\mathbf {R}} | \widehat {f} (y) | ^ {2} e ^ {y ^ {2}} d y \leqslant 1.
$$

**a)** 对每个整数 $n \in \mathbf{N}$，由下式定义的函数 $g_n$

$$
g _ {n} (z) = \left(\int_ {\mathbf {R}} f (x) x ^ {n} \exp (- z x ^ {2} / 2) d x\right) ^ {2}
$$

在开集 $\mathrm{U} = \{z \in \mathbf{C} \mid \mathcal{R}(z) > -1\}$（$\mathbf{C}$ 的）中是全纯的。

**b)** 对每个整数 $n \in \mathbf{N}$，由下式定义的函数 $h_n$

$$
h _ {n} (z) = \frac {(- 1) ^ {n}}{z ^ {2 n + 1}} \left(\int_ {\mathbf {R}} \widehat {f} (y) y ^ {n} \exp (- y ^ {2} / (2 z)) d y\right) ^ {2}
$$

在开集 $\mathrm{V} = \{z \in \mathbf{C} \mid \mathcal{R}(z^{-1}) > -1\} = \{z \in \mathbf{C} \mid |z + 1/2| > 1/2\}$（$\mathbf{C}$ 的）中是全纯的。

**c)** 存在一个全纯函数 $k_{0}$（在 $U \cup V = C - \{-1\}$ 中）使得 $k_{0}|U = g_{0}$ 且 $k_{0}|V = h_{0}$。

**d)** 函数 $k_{0}$ 为零。（证明存在 $c \in C$ 使得 $|k_{0}(z)| \leqslant c/|z+1|$（对所有 $z \in C - \{-1\}$），并对 $z \mapsto (z+1)k_{0}(z).$ 应用 Liouville 定理。）

**e)** 对 $n \in \mathbf{N}$ 用归纳法证明：存在一个全纯函数 $k_n$（取值于 $\mathrm{U} \cup \mathrm{V} = \mathbf{C} - \{-1\}$ 中），使得 $k_n | \mathrm{U} = g_n$ 且 $k_n | \mathrm{V} = h_n$；然后证明 $k_n = 0$ f) 我们有 $f = 0$。

**f)** 设 $a, b > 0$ 满足 $ab \geqslant 1$。若 $f \in \mathrm{L}^2(\mathbf{R})$ 满足

$$
\int_ {\mathbf {R}} | f (x) | ^ {2} e ^ {a x ^ {2}} d x <   + \infty , \qquad \int_ {\mathbf {R}} | \widehat {f} (y) | ^ {2} e ^ {b y ^ {2}} d y <   + \infty ,
$$

则 $f = 0$（“Hardy 不确定性原理”）。

## 解答

本习题的临界常数使用角频率。令
$$
F_0(y)=(2\pi)^{-1/2}\int_{\mathbf R} f(x)e^{-ixy}\,dx=(2\pi)^{-1/2}\widehat f(y/(2\pi)).
$$
在以下证明中，题面 b) 和加权条件中的 $\widehat f$ 应读作 $F_0$。若采用本章通常的 $\widehat f$，原结论有反例 $f(x)=ce^{-\pi x^2}$，取 $c\ne0$ 充分小就满足两条权重为 $1$ 的范数限制。

**a)、b)** 用含高斯权的 $L^2$ 假设和 Cauchy–Schwarz 控制积分。在 $\Re z>-1$ 的紧集上，乘上任意次$x$ 的幂仍可积，故 $g_n$ 全纯。对 $z^{-1}$ 及 $F_0$ 同样，得到 $h_n$ 在 $V$ 全纯。$1+\Re(1/z)>0$ 等价于 $|z+1/2|>1/2$。

**c)、e) 的粘合步骤** 对 $\Re z>0$，角频率变换把 $e^{-zx^2/2}$ 变为 $z^{-1/2}e^{-y^2/(2z)}$，且将乘 $x$ 变为 $i\partial_y$。用双线性 Fourier 配对，$\int f(x)x^ne^{-zx^2/2}\,dx$ 等于 $(-i)^nz^{-n-1/2}\int F_0(y)y^n e^{-y^2/(2z)}dy$ 加上低阶矩的线性组合。这来自高斯的 $n$ 阶导数的最高次幂，其余次数均小于 $n$。在 $n=0$ 时无余项；归纳中若 $h_j=0$（$j<n$），相应矩都为零。平方后即 $g_n=h_n$。$U\cap V$ 连通（直线右侧去掉与其边界相切的圆盘），由恒等定理可粘合在 $U\cup V=\mathbf C\setminus\{-1\}$ 上。

**d)、e) 的消失步骤** 加权 Cauchy–Schwarz 给
$$
|g_n(z)|\le C_n(1+\Re z)^{-n-1/2},\qquad
|h_n(z)|\le C_n(|z|^2+\Re z)^{-n-1/2}
$$
在各自定义域上成立。记 $w=z+1$，两分母的底数变为 $\Re w$ 和 $|w|^2-\Re w$，其最大者至少 $|w|^2/2$，必为正，故 $|k_n(z)|\le C_n'|z+1|^{-2n-1}$。于是 $(z+1)^{2n+1}k_n(z)$ 去除奇点后有界整，由 Liouville 定理为常数。沿 $z=-1+t$、$t\downarrow0$，用 $g_n$ 的界得乘积趋零，常数为零。此论证兼给 $n=0$ 及归纳步。

**f)** 令 $z=0$，诸矩 $\int x^nf(x)dx$ 均为零。加权可积性使 $F_0$ 延拓为整函数，其所有 Taylor 系数为零，故 $f=0$。书中末问在角频率下的 $ab\ge1$，通过对 $x$ 作伸缩使时域指数变成 $1$、频域指数变成 $ab$，再把振幅归一，即归于上述情况。在本章的 $2\pi$ 指数约定下，临界条件改为 $ab\ge4\pi^2$。

---
