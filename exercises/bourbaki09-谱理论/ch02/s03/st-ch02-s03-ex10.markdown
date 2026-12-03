## 题面

在第 II 章的所有习题中，我们按照 II，第 236 页推论 3，把 $R^{n}$（相应地，$(\mathbf{R}/\mathbf{Z})^{n}$、$Z^{n}$）的对偶与 $R^{n}$（相应地，$Z^{n}$、$(\mathbf{R}/\mathbf{Z})^{n}$）等同。对 $R^{n}$ 中的 x 与 y，我们记 $x \cdot y = \sum_{i} x_{i} y_{i}$。我们置 T = R/Z，并给 T 赋以其实 Lie 群结构（LIE，III，第 105 页，命题 11）。我们常把函数 f 的 Fourier 变换记作 $\widehat{f}$。

我们在 $\mathbf{N}^{*}$ 上定义 von Mangoldt 函数如下：$\Lambda(n)=0$（若 n 不是形如 $p^{k}$ 的数，其中 p 是素数且 $k\geqslant1$），而 $\Lambda(p^{k})=\log(p)$。

我们用 $\zeta$ 表示 $\mathbf{C} - \{1\}$ 上的全纯函数，它到满足如下条件的 $s \in \mathbf{C}$ （$\mathcal{R}(s) > 1$）组成的集合上的限制与 Riemann zeta 函数重合（II，第 266 页，练习 16）。

对 $x > 0$，我们置

$$
\psi (x) = \sum_ {1 \leqslant n \leqslant x} \Lambda (n).
$$

**a)** 证明：对所有 $s \in \mathbf{C}$（满足 $\mathcal{R}(s) > 1$），有

$$
\sum_ {n \geqslant 1} \Lambda (n) n ^ {- s} = - \frac {\zeta^ {\prime} (s)}{\zeta (s)}.
$$

**b)** 我们有

$$
\lim _ {x \to + \infty} \frac {\psi (x)}{x} = 1.
$$

（利用 II，第 266 页，练习 16 以及练习 9）。

**c)** 设 $\pi(x)$ 为 $\leqslant x$ 的素数的个数。证明

$$
\pi (x) \sim \frac {x}{\log (x)}
$$

（当 $x \to +\infty$）（“素数定理”，归于 Hadamard 与 de la Vallée Poussin）。

## 解答

**a)** 在 $\Re s>1$，Euler 乘积和它的对数级数绝对收敛，且在每个 $\Re s\ge1+\delta$ 上可逐项求导。具体地，
$$
\log\zeta(s)=\sum_p\sum_{k\ge1}\frac{p^{-ks}}{k},\qquad
-\frac{\zeta'(s)}{\zeta(s)}=\sum_p\sum_{k\ge1}(\log p)p^{-ks}.
$$
按素数幂重新编号即得所求 Dirichlet 级数。

**b)** 令 $\varphi(t)=\psi(e^t)$。它非负、递增，且由 $\Lambda(n)\le\log n$ 得 $\varphi(t)=O(e^t(1+t))$，所以满足练习 9 的可积性假设。对 $\Re s>1$ 交换求和与积分，得
$$
\int_0^\infty e^{-st}\varphi(t)\,dt
=\frac1s\sum_{n\ge1}\Lambda(n)n^{-s}
=-\frac{\zeta'(s)}{s\,\zeta(s)}.
$$
II.266 页练习 16 给出 $\zeta$ 在 $s=1$ 的简单极点，以及在 $\Re s=1,\ s\ne1$ 无零点。因此从右端减去 $1/(s-1)$ 后，所得函数在直线 $\Re s=1$ 的每一点都全纯延拓到邻域。有限覆盖给出沿任一紧线段的一致边界收敛。练习 9（采用正确归一化后的 Ikehara 定理）给出 $e^{-t}\psi(e^t)\to1$。

**c)** 令 $\theta(x)=\sum_{p\le x}\log p$。由于 $k\ge2$ 的素数幂中 $p\le\sqrt{x}$、$k\le\log_2 x$，有 $0\le\psi(x)-\theta(x)=O(\sqrt{x}(\log x)^2)=o(x)$。所以 $\theta(x)\sim x$。Abel 分部求和给出
$$
\pi(x)=\frac{\theta(x)}{\log x}
+\int_2^x\frac{\theta(t)}{t(\log t)^2}\,dt.
$$
$\theta(t)=O(t)$，将积分在 $\sqrt x$ 处分开，得到 $O(\sqrt x+x/(\log x)^2)=o(x/\log x)$。故 $\pi(x)\sim x/\log x$。

---
