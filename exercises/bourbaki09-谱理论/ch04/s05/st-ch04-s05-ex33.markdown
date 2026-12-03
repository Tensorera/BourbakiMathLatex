## 题面

除非另有说明，以下的希尔伯特空间均假定为复空间。

设 $n \in \mathbf{N}$ 。我们用 $\Delta$ 表示 $\mathrm{L}^2(\mathbf{R}^n)$ 上的拉普拉斯算子。

**a)** 对每个 $t \in R^{*}$ ，自同态 $e^{it\Delta}$ （属于 $\mathrm{L}^{2}(\mathbf{R}^{n})$ ）由下式给出

$$
e ^ {i t \Delta} f (x) = \frac {1}{(2 i t) ^ {n / 2}} \int_ {\mathbf {R} ^ {n}} f (y) e ^ {i | x - y | ^ {2} / (4 t)} d y
$$

若 $f\in \mathcal{L}^1 (\mathbf{R}^n)\cap \mathcal{L}^2 (\mathbf{R}^n)$ （利用傅里叶变换。）

**b)** 设 C 为 $\mathrm{L}^{2}(\mathbf{R}^{n})$ 上的酉算子，它由映射 $f \mapsto \mathrm{C}(f)$ （对 $f \in \mathcal{L}^{2}(\mathbf{R}^{n})$ 定义）通过过渡到商得到

$$
\mathrm{C} (f) (x) = \frac {1}{(2 i t) ^ {n / 2}} e ^ {\frac {i x ^ {2}}{4 t}} \mathcal {F} f \Big (\frac {x}{2 t} \Big)
$$

对 $x\in \mathbf{R}^n$

我们有 $e^{it\Delta} \to C$ （当 $t \to +\infty$ ），收敛是在赋有单收敛拓扑的空间 $\mathcal{L}(\mathrm{L}^{2}(\mathbf{R}^{n}))$ 中取的。

**c)** 假设 $1 \leqslant n \leqslant 3$ 。设 $g \in \mathcal{L}^{\infty}(\mathbf{R}^{n}) + \mathcal{L}^{2}(\mathbf{R}^{n})$ 为实值函数。用 u 表示部分算子 $u = \Delta + m_{g}$ ；它在 $\mathrm{L}^{2}(\mathbf{R}^{n})$ 上是自伴的（习题 14）。对 $f \in \mathcal{L}^{1}(\mathbf{R}^{n}) \cap \mathcal{L}^{2}(\mathbf{R}^{n})$ 与 $t \in R^{*}$ ，我们有

$$
e ^ {i t u} f (x) = \lim _ {k \rightarrow + \infty} \frac {1}{(2 i t / k) ^ {k n / 2}} \int_ {\mathbf {R} ^ {n k}} f (y _ {k}) \exp \left(\frac {i t}{k} \sum_ {i = 1} ^ {k} \left(\frac {| y _ {i} - y _ {i - 1} | ^ {2}}{4 (t / k) ^ {2}} - g (y _ {i})\right) d y \right.
$$

其中我们记 $y = (y_{1}, \ldots, y_{k})$ ，$y_{i} \in R^{n}$ 。

**d)** 对上一公式的解释。

## 解答

本书正文约定 $\Delta=-\sum_j\partial_j^2$，傅里叶变换核为 $e^{-2\pi i x\cdot\xi}$（IV.272）。在该约定和普通勒贝格测度下，题面核式有符号和归一化错误。以下写出相应的严格公式。

**(a)** 由 $\widehat{\Delta f}=4\pi^2|\xi|^2\widehat f$，$e^{-it\Delta}$ 的正确表达式为
$$
e^{-it\Delta}f(x)= (4\pi i t)^{-n/2}\int_{\mathbb R^n}e^{i|x-y|^2/(4t)} f(y)\,dy .
$$
$e^{it\Delta}$ 则将 $t$ 换成 $-t$。这里的复幂由 $\varepsilon+it$ 从右半平面取极限。证明时，先计算乘子 $e^{-4\pi^2(\varepsilon+it)|\xi|^2}$ 的逆傅里叶变换，得到高斯核 $(4\pi(\varepsilon+it))^{-n/2}\exp[-|x|^2/(4(\varepsilon+it))]$。当 $\varepsilon\downarrow0$，乘子强收敛于所需乘子。核与 $f$ 卷积则因 $f\in L^1$ 及核的一致有界而逐点收敛。两种极限由 $L^2$ 收敛列抽出几乎处处收敛子列而一致。

**(b)** 将对应的时变酉算子记作
$$
C_t f(x)=(4\pi i t)^{-n/2}e^{i|x|^2/(4t)}\widehat f(x/(4\pi t)).
$$
这是傅里叶变换、带归一化的伸缩及模一乘法的复合，故为酉算子。展开平方得 $e^{-it\Delta}f=C_t(e^{i|\cdot|^2/(4t)}f)$。因此 $\|e^{-it\Delta}f-C_t f\|_2\to0$。对题面左端的 $e^{it\Delta}$ 用 $C_{-t}$。这是一项时变渐近式，$C_t$ 并非固定算子。若要求固定的强极限，$n\ge1$ 时它不存在：傅里叶表示中两向量的矩阵元是可积密度在变量 $4\pi^2|\xi|^2$ 下的傅里叶变换（用极坐标），故由 Riemann–Lebesgue 引理趋于零；若有强极限则须为零，和酉算子保持非零向量范数矛盾。

**(c)** 按第 32 题，$h=t/k$ 时 $(e^{-ih\Delta}e^{-ihm_g})^k f$ 在 $L^2$ 中趋于 $e^{-itu}f$。用 (a) 逐次代入，其振荡积分表达式为
$$
(4\pi ih)^{-kn/2}\int_{\mathbb R^{nk}} f(y_k)
\exp\left(i\sum_{j=1}^k\left(\frac{|y_j-y_{j-1}|^2}{4h}-hg(y_j)\right)\right)
\,dy_1\cdots dy_k,\qquad y_0=x .
$$
严格地说，固定 $k$，可先把每个积分变量限在半径 $R$ 的球内，在 $L^2$ 中取 $R\to\infty$。这对应每个因子中插入球的乘法投影，投影趋于恒等，且乘法与传播因子一致有界，所以有限乘积强收敛。然后再令 $k\to\infty$。题面左端若写成 $e^{itu}$，则应把以上所有 $t$ 换成 $-t$。普通全空间重积分未必绝对收敛，强乘积公式也只给出 $L^2$ 极限。

**(d)** 各 $y_j$ 是以步长 $h$ 离散的路径节点，每步的相位为 $h|(y_j-y_{j-1})/h|^2/4-hg(y_j)$。指数中的和是离散的作用量，逐步积分和细分给出费曼路径积分的时间切片表达；在这里精确含义是 (c) 的强算子极限。

---
