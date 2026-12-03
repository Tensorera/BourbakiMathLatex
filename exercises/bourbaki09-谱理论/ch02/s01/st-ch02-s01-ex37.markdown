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

我们沿用前一习题的记号。

**a)** 设 $f\colon\mathbf{C}\to\mathbf{C}$ 是 $\mathcal{E}_{1/2}$ 的一个元素，使得 $f$ 在 $\mathbf{R}$ 上的限制属于 $\mathrm{L}^{2}(\mathbf{R})$。对每个 $z\in\mathbf{C}-\mathbf{Z}$，有

$$
f (z) = \frac {\sin (\pi z)}{\pi} \sum_ {n \in \mathbf {Z}} (- 1) ^ {n} \frac {f (n)}{z - n}.
$$

利用 Paley–Wiener 定理和习题 1 的公式 $a$)。

**b)** 设 $f \colon \mathbf{C} \to \mathbf{C}$ 是 $\mathcal{E}_{1/2}$ 中的一个元素，使得 $f$ 在 $\mathbf{R}$ 上有界。对每个 $z \in \mathbf{C} - \mathbf{Z}$，有

$$
f (z) = f (0) + \frac {\sin (\pi z)}{\pi} \Big (f ^ {\prime} (0) + \sum_ {n \in \mathbf {Z} - \{0 \}} (- 1) ^ {n} z \frac {f (n) - f (0)}{n (z - n)} \Big)
$$

（把前一问题应用于由 $z \mapsto (f(z) - f(0)) / z$（对 $z \neq 0$）所定义的、且把 0 映为 $f'(0)$ 的函数。）

**c)** 设 $f$ 是 $\mathcal{E}_{1/2}$ 中在 $\mathbf{R}$ 上有界的一个元素。则 $f'$ 在 $\mathbf{R}$ 上有界，且我们有

$$
\sup _ {x \in \mathbf {R}} | f ^ {\prime} (x) | \leqslant 2 \sup _ {x \in \mathbf {R}} | f (x) |
$$

（“Bernstein 不等式”；化归为对 $|f'(1/2)|$ 的界的估计并应用前一公式。）

**d)** 设 f 是 $E_{1/2}$ 的一个元素，使得 f 在 R 上的限制属于 $L^{2}(\mathbf{R})$。设 u 与 v 是 R 上由下式定义的 1-周期函数：

$$
u (t) = \widehat {f} (t) + \widehat {f} (t - 1), \quad v (t) = 2 i \pi (t \widehat {f} (t) + (t - 1) \widehat {f} (t - 1))
$$

（对 $0 \leqslant t < 1$）。对几乎每个 $t \in [-1, 1]$，有

$$
\widehat {f} (t) = (1 - | t |) u (t) + (2 i \pi) ^ {- 1} \mathrm{s} (t) v (t),
$$

且 u 与 v 的 Fourier 级数的系数分别是 $f(-n)$ 与 $f'(-n)$（对 $n \in Z$）。

**e)** 设 $f \in \mathcal{E}_{1/2}$ 同前一问题。对所有 $z \in \mathbf{C}$，我们有公式

$$
f (z) = \Big (\frac {\sin (\pi z)}{\pi} \Big) ^ {2} \Big \{\sum_ {n \in \mathbf {Z}} \frac {f (n)}{(z - n) ^ {2}} + \sum_ {n \in \mathbf {Z}} \frac {f ^ {\prime} (n)}{z - n} \Big \},
$$

其中级数在 $\mathcal{O}(\mathbf{C})$ 中对称地收敛，即在 $\mathbf{C}$ 的紧子集上一致收敛。（利用习题 1 的问题 $f$) 的公式。）

## 解答

用 Fourier 变换约定 $\widehat f(t)=\int f(x)e^{-2\pi i xt}\,dx$。第 36 题证明 $g=\widehat f$ 支于 $[-1/2,1/2]$，而反演给 $f(z)=\int g(t)e^{2\pi i tz}\,dt$，先在实轴上几乎处处成立，再由连续性与恒等定理得到整函数等式。

**(a)** $g$ 在此区间上的 Fourier 级数为 $\sum_n f(n)e^{-2\pi i nt}$，以 $L^2$ 收敛。逐项与 $e^{2\pi i tz}$ 配对，积分为
$$
f(n)\frac{\sin\pi(z-n)}{\pi(z-n)}.
$$
由 Cauchy–Schwarz，所得级数在避开整数的每个紧集上绝对一致收敛，得题式。

**(b)** $F(z)=(f(z)-f(0))/z$ 在 $0$ 作可去延拓 $F(0)=f'(0)$，仍属 $\mathcal E_{1/2}$，且实轴上在无穷端为 $O(|x|^{-1})$，故 $\left.F\right|_{\mathbb R}\in L^2$。将 (a) 用于 $F$，两边乘 $z$ 即得公式。

**(c)** 题面的常数 $2$ 不成立，$f(z)=\sin\pi z$ 即为反例。正确的上界为 $\pi\sup_{\mathbb R}|f|$，且该例取等。确实，在 (b) 逐项求导并代 $z=1/2$，$\sin\pi z$ 的导数项消失，而 $(z/[n(z-n)])'=-1/(z-n)^2$。用配对 $n\leftrightarrow1-n$ 得 $\sum_{n\in\mathbb Z}(-1)^n/(1/2-n)^2=0$，故
$$
f'(1/2)=-\frac1\pi\sum_{n\in\mathbb Z}\frac{(-1)^nf(n)}{(1/2-n)^2}.
$$
另有 $\sum_{n\in\mathbb Z}(1/2-n)^{-2}=\pi^2$，例如对区间 $[-1/2,1/2]$ 上的 $e^{\pi it}$ 应用 Fourier 级数的 Parseval 等式。对 $f$ 作实平移保持指数型和实轴一致范数，故估计适用于每个实点。

**(d)** 在 $0<t<1$，解定义 $u,v$ 的两元一次方程得
$$
g(t)=(1-t)u(t)+(2\pi i)^{-1}v(t),\quad
g(t-1)=t u(t)-(2\pi i)^{-1}v(t).
$$
后式按周期性给负半区间的公式。把周期化的被积函数平移回 $[-1,1]$，得
$\int_0^1u(t)e^{-2\pi int}\,dt=f(-n)$，且
$\int_0^1v(t)e^{-2\pi int}\,dt=f'(-n)$，第二式可对反演积分求导。

**(e)** 在 $[-1,1]$ 用 $u=\sum_nf(n)e^{-2\pi int}$ 与 $v=\sum_nf'(n)e^{-2\pi int}$ 的对称 $L^2$ 展开代入 (d)，再逐项积分反演。令 $w=z-n$，所需两个积分为
$$
\int_{-1}^1(1-|t|)e^{2\pi itw}dt=\left(\frac{\sin\pi w}{\pi w}\right)^2,\qquad
\int_{-1}^1\frac{\mathrm{s}(t)}{2\pi i}e^{2\pi itw}dt=\frac{\sin^2\pi w}{\pi^2 w}.
$$
它们可直接积分，在 $w=0$ 按可去延拓。所得即题式。配对中的 $L^2$ 误差乘以 $\sup_{z\in K}\|e^{2\pi itz}\|_{L^2([-1,1])}$，故在每个紧集 $K$ 上一致趋零，包括整数点。

---
