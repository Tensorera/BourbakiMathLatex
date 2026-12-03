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

我们把 $\mathbf{T}$ 与区间 [0,1[ 等同。对 $n \in \mathbf{Z}$，设 $e_n$ 是 $\mathbf{T}$ 的由 $t \mapsto \exp(2i\pi nt)$ 定义的酉特征标。对每个测度 $\mu \in \mathcal{M}^1(\mathbf{T})$ 与每个整数 $m \geqslant 1$，我们用

$$
\mathrm{S} _ {m} (\mu) = \sum_ {h = - m} ^ {m} \widehat {\mu} (h) e _ {h} \in \mathcal {C} (\mathbf {T})
$$

$\mu$ 的 Fourier 级数的第 m 个对称部分和。

实数的一个有限族 $(y_{1},\ldots,y_{k})$ 称为 T-无关的，如果 $(1,y_{1},\ldots,y_{k})$ 在 Q 上线性无关。这等价于说方程

$$
\sum_ {j = 1} ^ {k} m _ {j} y _ {j} = 0
$$

到 $\mathbf{T}$ 中（其中 $m_j \in \mathbf{Z}$）以零族为其唯一解。对 $t \in \mathbf{R}$，我们用 $t - (y_1, \ldots, y_k)$ 表示族 $(t - y_j)_j$。

**a)** 设 $n \geqslant 10^{6}$ 是整数。存在实数 $x_{1}, \ldots, x_{n}$（属于 [0,1]），使得

$$
\left| x _ {j} - j / n \right| \leqslant 1 0 ^ {- 4} n ^ {- 1}
$$

且使族 $\mathrm{E}_{n}=(x_{1},\ldots,x_{n})$ 是 T-无关的。

我们记

$$
\mu_ {n} = \frac {1}{n} \sum_ {j = 1} ^ {n} \varepsilon_ {x _ {j}}.
$$

这是 T 上的一个概率测度。

**b)** 设 $t\in \mathbf{R}$。我们有

$$
\frac {1}{n} \sum_ {j = 1} ^ {n} \frac {1}{| \sin (\pi (t - x _ {j})) |} \geqslant \frac {1}{5} \log n.
$$

**c)** 设 $t \in R$ 使得族 $t - E_{n}$ 是 T-无关的。存在 $m \in N^{*}$ 使得

$$
| \mathrm{S} _ {m} (\mu_ {n}) (t) | \geqslant \frac {2}{1 5} \log n.
$$

（应用 Kronecker 定理，参看习题 34）。

$d)$ 设 $t \in \mathbf{R}$ 使得族 $t - \mathrm{E}_n$ 不是 $\mathbf{T}$-无关的，并设 $m_1, \ldots, m_n$ 是不全为零的整数，使得

$$
\sum_ {j = 1} ^ {n} m _ {j} (t - x _ {j}) = 0
$$

（在 T 中）。若整数 $m_{j}$ 中有两个非零，则存在 $m \geqslant 0$ 使得

$$
| \mathrm{S} _ {m} (\mu_ {n}) (t) | \geqslant \frac {1}{1 0} \log n
$$

（取 j 使得 $m_{j} \neq 0$ 且 $|x_{j} - t|$ 最大；注意族 $t - (x_{i})_{i \neq j}$ 是 T-无关的，并应用 Kronecker 定理）。

**e)** 我们保留前一问题的假设，但设系数 $m_{j}$ 中只有一个非零，且 $t \notin E_{n}$。存在 $m \geqslant 0$ 使得

$$
| \mathrm{S} _ {m} (\mu_ {n}) (t) | \geqslant \frac {1}{1 0} \log n
$$

（注意族 $m_{j}(t - x_{i})_{i \neq j}$ 是 T-无关的，并应用 Kronecker 定理）。

**f)** 假设 $t \in E_{n}$。存在 $m \geqslant 0$ 使得

$$
| \mathrm{S} _ {m} (\mu_ {n}) (t) | \geqslant \frac {1}{1 0} \log n
$$

（族 $(x_{i})_{x_{i}\neq t}$ 是 T-无关的）。

**g)** 存在整数 $\mathrm{M} \geqslant 0$ 使得对每个 $t \in \mathbf{T}$，有

$$
\sup _ {0 \leqslant m \leqslant \mathrm{M}} | \mathrm{S} _ {m} (\mu_ {n}) (t) | \geqslant \frac {1}{2 0} \log n.
$$

**h)** 存在函数 $f_{n}\in\mathcal{C}^{\infty}(\mathbf{T})$ 与整数 $\mathrm{M}\geqslant0$ 使得

$$
\begin{array}{c} \operatorname{Supp} (f _ {n}) \subset \bigcup_ {j = 1} ^ {n} \Bigl [ \frac {j}{n} - \frac {2}{1 0 ^ {4} n}, \frac {j}{n} + \frac {2}{1 0 ^ {4} n} \Bigr ] \\ \int_ {j / n - 2 / (1 0 ^ {4} n)} ^ {j / n + 2 / (1 0 ^ {4} n)} f _ {n} = \frac {1}{n}, \qquad 1 \leqslant j \leqslant n \\ \sup _ {0 \leqslant m \leqslant M} | S _ {m} (f _ {n}) (t) | \geqslant \frac {1}{4 0} \log n, \qquad \text { for all } t \in \mathbf {T}. \end{array}
$$

**i)** 存在 $M \geqslant 1$ 与复数的一个有限族 $(a_{n})_{|n| \leqslant M}$，使得函数

$$
g _ {\mathrm{M}} (t) = \sum_ {k = - \mathrm{M}} ^ {\mathrm{M}} a _ {k} e _ {k} n
$$

满足

$$
\int_ {\mathbf {T}} | g _ {\mathrm{M}} (t) | d t \leqslant 2, \quad \inf _ {t \in \mathbf {T}} \sup _ {0 \leqslant m \leqslant \mathrm{M}} | \mathrm{S} _ {m} (g _ {\mathrm{M}}) (t) | \geqslant \frac {1}{4 0} \log n.
$$

**j)** 存在 $\varphi\in\mathrm{L}^{1}(\mathbf{T})$ 使得 $\widehat{\varphi}(h)=0$（当 $h<0$ 时），且使得级数

$$
\sum_ {h \geqslant 1} \widehat {\varphi} (h) e _ {h} (t)
$$

对每个 $t \in \mathbf{T}$ 发散（“Kolmogorov 定理”）。

$$
g _ {k} = \sum_ {n = - \mathrm{N} _ {k}} ^ {\mathrm{N} _ {k}} a _ {k, n} e _ {n}
$$

（存在整数的一个序列 $\mathbf{N}_k$ 以及一个函数序列

满足 $\| g_k\| _1\leqslant 2$ 且

$$
\inf _ {t \in \mathbf {T}} \sup _ {0 \leqslant m \leqslant \mathrm{N} _ {k}} | \mathrm{S} _ {m} (g _ {k}) (t) | \geqslant 2 ^ {2 k}.
$$

设 $\widetilde{g}_k = e_{\mathrm{M}_k}g_k$，其中 $\mathrm{M}_k$ 是一个充分大的整数；置 $\varphi = \sum_{k\geqslant 1}2^{-k}\widetilde{g}_k.$

## 解答

固定 $n\ge10^6$，写 $\delta=10^{-4}$，并以 $d$ 表示 $\mathbb T$ 上的圆周距离。

**(a)** 依次在距离 $j/n$ 小于 $\delta/n$ 且位于 $(0,1)$ 的非空区间内选 $x_j$，避开 $1,x_1,\ldots,x_{j-1}$ 的有理线性张成。该张成可数，故每次都可以选，且所得族 $\mathbb T$-无关。

**(b)** 从 $t$ 沿同一方向排列均匀网格的点，取最先的 $M=\lfloor n/2\rfloor$ 个，第 $r$ 个与 $t$ 的圆周距离不超过 $r/n$。替换成对应的 $x_j$ 后，距离至多 $(r+\delta)/n$。由 $|\sin(\pi u)|\le\pi d(u,0)$，即使从和中删去任一个指标，余下各项之和除以 $n$ 仍至少为
$$
\frac1\pi\sum_{r=2}^M\frac1{r+\delta}
\ge\frac1\pi\bigl[\log n-\log(4+2\delta)\bigr]>\frac15\log n.
$$
若其中有分母为零的项，可按 $+\infty$ 解释。最后的不等式在 $n\ge10^6$ 成立。

**(c)** 置 $y_j=t-x_j$。所有 $y_j$ 非整数时，
$$
S_m(\mu_n)(t)=\frac1n\sum_j
\frac{\sin(2\pi m y_j+\pi y_j)}{\sin(\pi y_j)}.
$$
无关性和 Kronecker 定理使 $(m y_j)_j$ 在 $\mathbb T^n$ 稠密（$m\ge1$）。取相位使每个分子近于分母的符号，所得和逼近 $\frac1n\sum_j|\sin(\pi y_j)|^{-1}$，由 (b) 可取到所需界。

**(d)** 关系 $\sum_j m_jy_j=0$ 中，非零的关系必有 $\sum_jm_j\ne0$，否则与 $E_n$ 的无关性冲突。两组关系按各自系数和消去 $t$，说明它们必成比例。选两个非零坐标中的与 $t$ 圆周距离较远者 $x_j$，利用所有 $x_i$ 的两两距离至少 $(1-2\delta)/n$，得 $d(y_j,0)\ge (1-2\delta)/(2n)$。因 $d(y_j,0)\le1/2$，
$$
A_j:=\frac1{n|\sin(\pi y_j)|}
\le\frac1{n\sin(\pi(1-2\delta)/(2n))}<0.64.
$$
此时没有 $y_i=0$ 在 $\mathbb T$ 上，否则只含一个坐标的关系与给定关系不成比例。由关系的唯一方向，去掉第 $j$ 个坐标后其余族无关。选择 $m$ 使其余分子的符号和模尽可能接近各自目标，舍去的项最坏只贡献 $-A_j$。由 (b)，可使 $S_m$ 从下方任意逼近或超过 $\frac15\log n-2A_j$ 的下侧，此数严格大于 $\frac1{10}\log n$。

**(e)** 唯一出现的 $y_j$ 是非零有理圆周点。取正分母 $q$ 使 $qy_j=0$。由 (d) 中关系唯一性的论证，$(qy_i)_{i\ne j}$ 无关。取 $m=q\ell$ 后，第 $j$ 项的 Dirichlet 核值等于 $1$；对其余项用 Kronecker 定理，并用 (b) 删除一项后的界，即可取到 $\frac1{10}\log n$。

**(f)** 在 $t=x_j$ 时，第 $j$ 项的 Dirichlet 核值为 $2m+1$，其余项各自有与 $m$ 无关的界，故 $S_m(\mu_n)(t)$ 本身趋于 $+\infty$。

**(g)** 从 (c)–(f) 知每点都属于某个开集 $\{t:|S_m(\mu_n)(t)|>\frac1{20}\log n\}$。由紧性取有限子覆盖，再取其中最大的 $m$ 为 $M$。

**(h)** 把每个 $\delta_{x_j}/n$ 换成以 $x_j$ 为中心、支于半宽小于 $\delta/n$ 的非负光滑周期小丘，积分保持 $1/n$。它们支在题给小弧内，且小弧两两不交（在 $\mathbb T$ 上理解）。宽度趋零时，每个 Fourier 系数趋原测度的系数，故 $0\le m\le M$ 的有限组部分和都一致逼近原部分和。取足够窄，可把逼近误差压到 $(\log n)/160$ 以下，保留题给下界且有严格余量。

**(i)** 用 Fejér 多项式一致逼近 (h) 所得 $f_n$，取次数 $M'$ 大于原来的 $M$。这不增加 $\|f_n\|_1=1$。对于有限个 $m\le M$，部分和也一致趋于 $S_m(f_n)$，故选足够大的 $M'$ 可保留 $(\log n)/40$ 的下界。以 $M'$ 作题中的新 $M$，即得多项式及其范数界。

**(j)** 对每个 $k$ 把 (i) 的网格大小取得使 $(\log n)/40\ge2^{2k}$，写所得多项式为 $g_k$，频率在 $[-N_k,N_k]$。选 $M_k$ 使各平移频段 $[M_k-N_k,M_k+N_k]$ 严格递增且互不交，第一段也完全为正。于是
$$
\varphi=\sum_{k\ge1}2^{-k}e_{M_k}g_k
$$
在 $L^1$ 中收敛，且 Fourier 系数只在这些正频段出现。固定 $t$，每个 $k$ 存在半径 $m\le N_k$ 使 $|\sum_{|j|\le m}\widehat g_k(j)e_j(t)|\ge2^{2k}$。对应正频段 $[M_k-m,M_k+m]$ 上，$\varphi$ 的和是它乘 $2^{-k}e_{M_k}(t)$，模至少为 $2^k$。这些频段都趋向无穷，违背 Cauchy 条件。因此正频 Fourier 级数处处发散。

---
