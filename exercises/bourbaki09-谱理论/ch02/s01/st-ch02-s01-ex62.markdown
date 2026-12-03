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

我们把 $\mathbf{T}$ 与区间 $[-1/2, 1/2]$ 等同。设 $f$ 是 $\mathbf{R}/\mathbf{Z}$ 上由 $f(x) = s(x)$（符号函数）定义的函数。设 $s_n$ 为对称部分和

$$
s _ {n} (x) = \sum_ {h = - n} ^ {n} \widehat {f} (h) e ^ {2 i \pi h x}
$$

，即 f 的 Fourier 级数的对称部分和。

**a)** 对每个 $x \neq 0$（在 $\mathbf{T}$ 中），有 $s_n(x) \to f(x)$（当 $n \to +\infty$）。

**b)** 设 $n \geqslant 1$ 且 $0 < x \leqslant 1/2$。我们有

$$
s _ {2 n} (x) = \frac {\sin (2 \pi n x)}{2 \sin (\pi x)}.
$$

**c)** 我们有

$$
\lim _ {n \rightarrow + \infty} s _ {2 n} \left(\frac {1}{4 n}\right) = 2 \int_ {0} ^ {1 / 2} \frac {\sin (2 \pi x)}{\pi x} d x,
$$

并且这个极限属于区间 $]1,2[$（“Gibbs 现象”）。

## 解答

**a)** 取代表元于 $(-1/2,1/2]$。直接积分得 $\widehat f(0)=0$，且 $h\ne0$ 时 $\widehat f(h)=(1-(-1)^h)/(\pi i h)$。Dirichlet 收敛定理给出左右极限的平均值，所以在 $x\notin\{0,1/2\}$ 有 $s_n(x)\to f(x)$，在两个跳点各有 $s_n(x)=0$。题面 a) 还须排除 $1/2$，或令该点的函数值等于 $0$。

**b)** 由系数相加，
$$
s_{2n}(x)=\frac4\pi\sum_{j=1}^n\frac{\sin(2\pi(2j-1)x)}{2j-1}
=\frac4\pi\int_0^x\frac{\pi\sin(4\pi nt)}{\sin(2\pi t)}\,dt.
$$
第二式利用 $\sum_{j=1}^n\cos((2j-1)u)=\sin(2nu)/(2\sin u)$，积分的被积函数在端点取连续延拓值。题面 b) 的商式不成立，例如 $n=1,x=1/4$ 时该式右端为 $1/\sqrt2$，而 $s_2(1/4)=4/\pi$。

**c)** 在 b) 的有限和中令 $x=1/(4n)$，即取连续函数 $t\mapsto\sin(2\pi t)/t$ 在 $[0,1/2]$ 的中点 Riemann 和，得极限
$$
\frac2\pi\int_0^{1/2}\frac{\sin(2\pi t)}{t}\,dt
=\frac2\pi\int_0^\pi\frac{\sin u}{u}\,du .
$$
它小于 $2$，因为 $\sin u<u$ 对 $u>0$ 成立。它大于 $1$，因为 $\int_0^\infty\sin u/u\,du=\pi/2$ 而从 $\pi$ 开始的各半周期积分交错且绝对值严格递减，尾项总和为负。Dirichlet 积分的值也可由 $\int_0^\infty e^{-s u}\sin u/u\,du=\arctan(1/s)$ 令 $s\downarrow0$ 得到；分部积分给出关于 $s\ge0$ 一致的尾界 $2/R$。

---
