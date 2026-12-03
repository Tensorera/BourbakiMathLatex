## 题面

在第 II 章的所有习题中，我们按照 II，第 236 页推论 3，把 $R^{n}$（相应地，$(\mathbf{R}/\mathbf{Z})^{n}$、$Z^{n}$）的对偶与 $R^{n}$（相应地，$Z^{n}$、$(\mathbf{R}/\mathbf{Z})^{n}$）等同。对 $R^{n}$ 中的 x 与 y，我们记 $x \cdot y = \sum_{i} x_{i} y_{i}$。我们置 T = R/Z，并给 T 赋以其实 Lie 群结构（LIE，III，第 105 页，命题 11）。我们常把函数 f 的 Fourier 变换记作 $\widehat{f}$。

设 $(a_{n})_{n\in \mathbf{N}}$ 为一列复数，满足：存在实数 $A\geqslant 0$，使得 $n|a_n|\leqslant A$（对所有 $n\in \mathbf{N}$）。对 $z\in \mathbf{C}$（模 $<  1$），置 $\varphi (z) = \sum_{n\geqslant 0}a_nz^n$。

我们假设存在 $\ell \in \mathbf{C}$ 使得

$$
\lim_{\substack{x\in \mathbf{R}_{+}\\ x <   1}}\varphi (x) = \ell .
$$

对 $t\in \mathbf{R}_+^*$，置

$$
g (t) = \sum_ {0 \leqslant n \leqslant t ^ {- 1}} a _ {n}, \quad \mathrm{F} (t) = \varphi (e ^ {- t}).
$$

我们用 $dx$ 表示 $\mathbf{R}$ 上的 Lebesgue 测度，以及它在 $\mathbf{R}_{+}^{*}$ 上的限制。

**a)** 设 $s \leqslant t$ 为 $\mathbf{R}_{+}^{*}$ 中的元素。我们有

$$
| g (s) - g (t) | \leqslant | a _ {[ t ^ {- 1} + 1 ]} | + A \log \left(\frac {t}{s}\right).
$$

**b)** 函数 g 当 $t \rightarrow 0$ 时是缓变的。

**c)** 对每个 $t \in R_{+}^{*}$，函数 $x \mapsto g(t/x)xe^{-x}$ 在 $R_{+}^{*}$ 上关于 Haar 测度 $x^{-1}dx$ 是可积的。

**d)** 对 $0 < x < 1$，有

$$
\varphi (x) = \sum_ {n \geqslant 0} g \left(\frac {1}{n}\right) \left(x ^ {n} - x ^ {n + 1}\right).
$$

**e)** 设 $f(x) = xe^{-x}$（对 $x \in R_{+}^{*}$）。我们有 $f \in \mathrm{L}^{1}(\mathbf{R}_{+}^{*}, dx/x)$；它的积分等于 1，并且我们有 F = g * f。

$f)$ 函数 $g$ 属于 $\mathrm{L}^{\infty}(\mathbf{R}_{+}^{*})$。（证明 $\mathrm{F}-g$ 是有界的（利用 $a$ ) 以及假设）。）

$g)$ 函数 $f$ 在群 $\mathbf{R}_{+}^{*}$ 上的 Fourier 变换不取零值。（把 $\mathcal{F}(f)$ 等同于函数 $y\mapsto\Gamma(1+iy)$ 并利用 FVR, VII。）

**h)** 我们有

$$
\sum_ {n = 0} ^ {+ \infty} a _ {n} = \ell .
$$

这个命题就是 Littlewood 的“Tauber 型”定理。关于序列 $(a_n)$ 的假设，即 $a_n = \mathrm{O}(1/n)$，还可以减弱：只需存在常数 $A \geqslant 0$，使得 $na_n \geqslant -A$（对每个整数 $n \geqslant 1$）（“Hardy–Littlewood Tauber 型定理”，例如参看 J. KOREVAAR, Tauberian theory, Grundlehren math. wiss. 329, Springer (2004), Th. 7.4, 第 16 页；读者应注意不要把这个定理与 FVR, I, 第 50 页, 练习 18 中的定理混淆）。

## 解答

**a)** 记 $m=\lfloor 1/t\rfloor+1$、$N=\lfloor 1/s\rfloor$。若 $N\ge m$，则
$$
|g(s)-g(t)|\le |a_m|+A\sum_{n=m+1}^{N}\frac1n
\le |a_m|+A\log(N/m)\le |a_m|+A\log(t/s).
$$
若 $N<m$，左端为零。

**b)** 在乘法群上，当 $| \log u |$ 很小且 $t$ 充分接近 $0$ 时，对 $t$ 和 $tu$ 中较小者与较大者应用 a)。其中对数项至多 $A|\log u|$，第一项一致趋零，因为其下标趋无穷且 $|a_m|\le A/m$。这正是缓变条件。

**c)** 调和和的估计给出 $|g(v)|\le C(1+\log_+(1/v))$，所以 $\int_0^\infty |g(t/x)|e^{-x}dx<\infty$。

**d)** $n=0$ 一项中的 $g(1/0)$ 按 $g(+\infty)=a_0$ 解读。令 $S_n=\sum_{j=0}^n a_j$，则对 $n\ge1$，$g(1/n)=S_n$。由 $S_n=O(1+\log(n+1))$，可交换绝对收敛的和，得到
$$
\sum_{n\ge0} S_n (x^n-x^{n+1})
=\sum_{j\ge0} a_j\sum_{n\ge j}(x^n-x^{n+1})
=\sum_{j\ge0}a_jx^j.
$$

**e)** $\int f(x)dx/x=\int_0^\infty e^{-x}dx=1$。按 $x\in[nt,(n+1)t)$ 分割 c) 中的积分，此时 $g(t/x)=S_n$。于是 $(g*f)(t)=\sum_{n\ge0}S_n(e^{-nt}-e^{-(n+1)t})=F(t)$。

**f)** 对 $t$ 与 $t/x$ 使用 a)，有 $|g(t/x)-g(t)|\le A(1+|\log x|)$，因此
$$
|F(t)-g(t)|\le A\int_0^\infty (1+|\log x|)e^{-x}dx
$$
与 $t$ 无关。$F$ 在 $t\downarrow0$ 时有有限极限，在 $t\to\infty$ 时趋于 $a_0$，且连续，故有界。遂 $g$ 有界。

**g)** 按 $\mathbf R_+^*$ 的特征标 $x\mapsto x^{-iy}$ 参数化，其 Fourier 变换为
$$
\int_0^\infty e^{-x} x^{iy}dx=\Gamma(1+iy).
$$
Gamma 函数无零点。

**h)** 对 $F=g*f$ 使用 Wiener 的 Tauber 定理 II.253 页推论 2 b)，滤子取 $t\downarrow0$。由 b)、e)、f)、g)，得到 $g(t)\to\ell$。在 $t=1/n$ 上取极限即 $\sum_{j=0}^\infty a_j=\ell$。

---
