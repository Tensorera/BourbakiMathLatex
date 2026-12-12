## 题面

设 $f$ 是一个 (H) 函数，在 $+\infty$ 的某个邻域上凸，且满足 $f(x) \gg x$ 。对每个 $\alpha > 0$ ，设 $x_{\alpha}$ 是使 $f'(x_{\alpha}) = (1 + \alpha)f'(x)$ 的点。

a) 若 $f$ 的阶为 $+\infty$ （相对于 $x$ ），证明

$$
x _ {\alpha} - x \sim \log (1 + \alpha) \frac {f (x)}{f ^ {\prime} (x)}
$$

（利用命题 2 (V, p.~251) 与 4 (V, p.~255)，把泰勒公式应用于 $\log f'(x)$ ）。证明 $\left(f(x_{\alpha}) - (x_{\alpha} - x)f'(x_{\alpha})\right)/f(x)$ 趋于 $(1 + \alpha)\left(1 - \log(1 + \alpha)\right)$ （当 $x$ 趋于 $+\infty$ 时）。

b) 若 $f$ 的阶为 $r > 1$ （相对于 $x$ ），证明

$$
x _ {\alpha} \sim (1 + \alpha) ^ {1 / (r - 1)} x
$$

（注意由 V, p.~255 的命题 4，若 $f_{1}$ 的阶为 0（相对于 $x$ ），则 $f_{1}(kx) \sim f_{1}(x)$ 对每个常数 $k$ 成立）。推出 $\left(f(x_{\alpha}) - (x_{\alpha} - x)f'(x_{\alpha})\right) / f(x)$ 趋于

$$
r (1 + \alpha) - (r - 1) (1 + \alpha) ^ {r / (r - 1)}
$$

（当 $x$ 趋于 $+\infty$ 时）。

c) 最后设 $f$ 相对于 $x$ 的阶为 1。令 $f(x) = xf_1(x)$ ，证明

$$
x _ {\alpha} - x \sim \log (1 + \alpha) \frac {f _ {1} (x)}{f _ {1} ^ {\prime} (x)}
$$

（考察 $f_{1}$ 的反函数，其阶为 $+\infty$ （相对于 $x$ ））。推出 $\left(f(x_{\alpha}) - (x_{\alpha} - x)f'(x_{\alpha})\right) / f(x)$ 趋于 $-\infty$ （当 $x$ 趋于 $+\infty$ 时）。

类似地，设 $x_{\alpha}'$ 是使 $f'(x_{\alpha}') = (1 - \alpha)f'(x)$ 的点（ $0 < \alpha < 1$ ）。叙述与前面类似的表达 $x - x_{\alpha}'$ 的主部以及

$$
\left(f (x _ {\alpha} ^ {\prime}) + (x - x _ {\alpha} ^ {\prime}) f ^ {\prime} (x _ {\alpha} ^ {\prime})\right) / f (x)
$$

（当 $x$ 趋于 $+\infty$ 时）的极限的公式。

由这些结果断定： $f$ 是 $+\infty$ 的某个邻域上的正则凸函数 (V, p.~260, exerc. 5)。

## 解答

统一以 $\rho>0$ 表示导数的倍数，$y$ 由 $f'(y)=\rho f'(x)$ 定义。对右侧取 $\rho=1+\alpha$，左侧取 $\rho=1-\alpha$。凸性及 Hardy 函数导数的最终固定符号保证 $f'$ 最终严格递增到无穷。两种切线值均写成 $[f(y)+(x-y)f'(y)]/f(x)$。

**a)** 令 $a(x)=f(x)/f'(x)$。 由 $\log f\gg\log x$ 和 Hardy 比较有 $a=o(x)$，继而 $a'=o(1)$（导数有极限，用均值定理）。因此在有界 $u$ 区间内，$a(x+ua(x))/a(x)\to1$ 一致成立。积分 $(\log f)'=1/a$，得 $f(x+ua(x))/f(x)\to e^u$，而 $f'=f/a$ 给出同样的导数比值。用任意两常数夹住 $\log\rho$ 并利用 $f'$ 单调，得到
$$
y-x\sim a(x)\log\rho,\qquad
\frac{f(y)+(x-y)f'(y)}{f(x)}\longrightarrow\rho(1-\log\rho).
$$
左边所求的正距离 $x-y$ 因而等价于 $-a(x)\log\rho$。

**b)** 若阶为 $r>1$，有 $xf'/f\to r$。积分对数导数可得对每个 $s>0$，$f(sx)/f(x)\to s^r$，故 $f'(sx)/f'(x)\to s^{r-1}$。取 $s$ 从两侧夹住 $b=\rho^{1/(r-1)}$，可知 $y/x\to b$，且 $f(y)/f(x)\to b^r$。于是切线比值趋于 $r\rho-(r-1)\rho^{r/(r-1)}$。左右距离分别等价于 $(b-1)x$（$\rho>1$）及 $(1-b)x$（$\rho<1$）。

**c)** 令 $L=f/x$，它趋于无穷且 $xL'/L\to0$，从而 $f'\sim L$，并有 $L(sx)\sim L(x)$ 对各固定 $s>0$ 成立。故 $L(y)/L(x)\to\rho$，右侧 $y/x\to\infty$，左侧 $y/x\to0$。题面右距离的具体等价式一般不成立。例如 $f=x\log x$ 时 $y=e^\alpha x^{1+\alpha}$，与 $\log(1+\alpha)x\log x$ 不等价。左距离的主部为 $x$；右距离等价于 $y$，由 $f'$ 的反函数给出。

写 $W(t)=t^2L'(t)=tf'(t)-f(t)$。它最终非负且因凸性而非减。对右侧 $y>Mx$（$M>1$ 固定，$x$ 充分大），
$$
L(y)-L(Mx)=\int_{Mx}^y\frac{W(t)}{t^2}\,dt\le\frac{W(y)}{Mx}.
$$
由于左侧与 $(\rho-1)L(x)$ 等价，让 $M$ 任意大即得 $W(y)/(xL(x))\to+\infty$。切线比值为 $\rho xf'(x)/f(x)-W(y)/f(x)$，故趋于 $-\infty$。在左侧，
$$
W(y)/f(x)=(y/x)\,(yL'(y)/L(y))\,(L(y)/L(x))\to0,
$$
所以切线比值趋于 $\rho$。

三种情形中，两个方向的切线比值极限均严格小于 $1$。前两种的极限作为 $\rho$ 的函数在 $\rho=1$ 取得严格最大值 $1$，可由求导直接核对。以 $y$ 作为第 3 节习题 5 的合法取点，两个下确界的上极限也严格小于 $1$。据该题判据，$f$ 正则凸。

---
