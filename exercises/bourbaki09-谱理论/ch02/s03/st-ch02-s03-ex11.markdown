## 题面

在第 II 章的所有习题中，我们按照 II，第 236 页推论 3，把 $R^{n}$（相应地，$(\mathbf{R}/\mathbf{Z})^{n}$、$Z^{n}$）的对偶与 $R^{n}$（相应地，$Z^{n}$、$(\mathbf{R}/\mathbf{Z})^{n}$）等同。对 $R^{n}$ 中的 x 与 y，我们记 $x \cdot y = \sum_{i} x_{i} y_{i}$。我们置 T = R/Z，并给 T 赋以其实 Lie 群结构（LIE，III，第 105 页，命题 11）。我们常把函数 f 的 Fourier 变换记作 $\widehat{f}$。

我们如下定义 Möbius 函数 $\mu$（在 $\mathbf{N}^*$ 上）：$\mu(n) = (-1)^k$（若 $n$ 是 $k$ 个两两不同的素因子之积），否则 $\mu(n) = 0$。

对 $x > 0$，我们置

$$
\mathrm{M} (x) = \sum_ {n \leqslant x} \mu (n), \quad f (x) = \frac {\mathrm{M} (x)}{x}.
$$

**a)** 证明：对 $\mathcal{R}(s) > 1$，有

$$
\sum_ {n \geqslant 1} \mu (n) n ^ {- s} = \frac {1}{\zeta (s)}.
$$

**b)** 证明 f 是有界的，且 $f(y) - f(x) = \mathrm{O}((y - x)/x)$（对 $y \geqslant x \geqslant 1$），从而 f 在群 $R_{+}^{*}$ 上当 x 趋于 $+\infty$ 时是缓变的。

**c)** 设 $a, b \in R_{+}^{*}$。对 $x \textgreater{} 0$，设 [x] 为 x 的整数部分。我们置 $g_{0}(t) = [t^{-1}]$（对 $t \in R_{+}^{*}$），并置

$$
g (t) = 2 g _ {0} (t) - a g _ {0} (a t) - b g _ {0} (b t).
$$

函数 g 在 $R_{+}^{*}$ 上关于 Lebesgue 测度可积。若 $s \in C$ 且 $\mathcal{R}(s) > 0$，则

$$
\int_ {0} ^ {+ \infty} g (t) t ^ {s} d t = (2 - a ^ {- s} - b ^ {- s}) \frac {\zeta (1 + s)}{1 + s}.
$$

$d)$ 我们有 $\int_{0}^{+\infty} g(t)t^{ix} dt \neq 0$（对所有 $x \in \mathbf{R}$）。（利用 II，第 266 页，练习 16 的 $j$ )。）

**e)** 证明 $\int_0^{+\infty} g(t / x)f(t)dt = o(x)$（当 $x \to +\infty$）。推出 $\mathrm{M}(x) = o(x)$（当 $x \to +\infty$）。

（可以初等地证明这个结果与素数定理等价，参看练习 10；例如参看 H. IWANIEC and E. KOWALSKI, Analytic number theory, A.M.S Coll. Publ. 53 (2004), 第 31--32 页。）

## 解答

**a)** 对 $\Re s>1$，Euler 乘积的倒数 $\prod_p(1-p^{-s})$ 绝对收敛。展开后只有无平方因子的整数有贡献，其系数是其互异素因子数的奇偶号，故给出 $\sum_{n\ge1}\mu(n)n^{-s}=1/\zeta(s)$。

**b)** $|M(x)|\le x$，故 $|f|\le1$。当 $y\ge x\ge1$，
$$
|f(y)-f(x)|\le \frac{\lfloor y\rfloor-\lfloor x\rfloor}{y}
+\frac{y-x}{y}
\le \frac{2(y-x)+1}{x}.
$$
这足以推出乘法群上的缓变。题面省略了 $1/x$ 误差，因而其对所有实 $y\ge x$ 的估计一般不成立。若 $y$ 取某个 $\mu(y)\ne0$ 的整数而 $x\uparrow y$，左端趋于 $|\mu(y)|/y$，右端的 $(y-x)/x$ 则趋于零。

**c)** $g_0(t)=t^{-1}+O(1)$ 当 $t\downarrow0$，三项的 $t^{-1}$ 项抵消，故 $g$ 在零附近有界，且其支集在一个有界区间内。$\Re s>0$ 时，按 $g_0(t)=\sum_{n\ge1}1_{(0,1/n]}(t)$ 展开并绝对求和，
$$
\int_0^\infty g_0(t)t^sdt=\frac1{1+s}\sum_{n\ge1} n^{-1-s}.
$$
将另外两项分别换元，便乘上总因子 $2-a^{-s}-b^{-s}$。

**d)** 这里须选 $a,b$，结论对任意二者不成立，例如 $a=b=1$ 给出 $g=0$。可取 $a=2,b=3$。当 $x\ne0$，若 $2-a^{-ix}-b^{-ix}=0$，两个单位模复数都须为 $1$，这与 $\log 2/\log 3$ 无理矛盾。并且 $\zeta(1+ix)\ne0$，见 II.266 页练习 16 j)。利用有界支集及零附近有界将 c) 中积分连续延至 $\Re s=0$。在 $s=0$ 处，$\zeta(1+s)\sim1/s$ 且 $2-a^{-s}-b^{-s}=s(\log a+\log b)+O(s^2)$，故积分为 $\log a+\log b>0$。

**e)** 由约数和恒等式 $\sum_{n\mid j}\mu(n)=1_{j=1}$，有 $\sum_{n\le u}M(u/n)=1$ 对 $u\ge1$ 成立。又 $f(t)=0$ 对 $t<1$，所以展开整部后只涉有限个非零项，且
$$
\int_0^\infty g_0(t/x)f(t)\,dt
=\sum_{n\le x}\int_1^{x/n} M(t)\frac{dt}{t}
=\int_1^x\sum_{n\le u}M(u/n)\frac{du}{u}
=\log x
$$
当 $x\ge1$，当 $x<1$ 则积分为零。于是所求积分等于 $2\log_+x-a\log_+(x/a)-b\log_+(x/b)=O(1+\log x)=o(x)$。以 $\log a+\log b$ 归一化 $g$，d) 给出练习 3 的无零点条件，b) 给出 $f$ 的有界和缓变。练习 3 b) 得 $f(x)\to0$，即 $M(x)=o(x)$。

---
