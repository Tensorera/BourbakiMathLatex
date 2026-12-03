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

**a)** 设 $n \in N$，并设 $f \in \mathcal{S}(\mathbf{R}^{n})$。从 $R \times R^{n}$ 到 C 的、由下式定义的函数

$$
u (t, x) = \int_ {\mathbf {R} ^ {n}} \widehat {f} (y) \exp (2 \pi i x \cdot y - 4 \pi^ {2} t \| y \| ^ {2}) d y
$$

对 $(t,x)\in\mathbf{R}\times\mathbf{R}^{n}$ 满足

$$
\left\{ \begin{array}{l} u (0, x) = f (0, x) \\ \partial_ {t} u = i \Delta_ {2} u, \end{array} \right.\tag{1}
$$

（“Schrödinger 方程”）其中

$$
\Delta_ {2} u = \sum_ {i = 1} ^ {n} \partial_ {x _ {i}} ^ {2} u.
$$

**b)** 函数 $u$ 是 (1) 的唯一解，使得 $t \mapsto (x \mapsto u(t,x))$ 属于 $\mathcal{C}^{\infty}(\mathbf{R},\mathcal{S}(\mathbf{R}^{n}))$。

## 解答

**a)** Schrödinger 方程的指数应为 $2\pi ix\cdot y-4\pi^2it\|y\|^2$，初值应为 $f(x)$。题面的实指数在 $t\ge0$ 对应热方程，对任意 Schwartz 数据在负 $t$ 时甚至可能不可积。改正后乘子模为 $1$，时间导数和空间导数只引入 $y$ 的多项式，故可以逐次求导，且所得时间曲线在 Schwartz 空间中光滑。求导给出 $\partial_t u=i\Delta_2u$，初值由 Fourier 反演得到。

**b)** 对空间变量做 Fourier 变换，将方程化为 $\partial_t\widehat u(t,y)=-4\pi^2i\|y\|^2\widehat u(t,y)$。在每个 $y$ 处用标量常微分方程唯一性得到上述乘子解，再由反演得唯一性。

---
