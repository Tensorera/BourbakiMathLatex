## 题面

设 $n \in \mathbf{N}$ ，U 是 $\mathbf{R}^n$ 的开集。我们用 $\mu$ 表示 U 上的勒贝格测度。对 $m \in \mathbf{N}$ ，我们记 $\boldsymbol{m} = (m, \ldots, m) \in \mathbf{N}^n$ 。

**a)** 设 $f \in \mathcal{D}(\mathrm{U})$ 。假设存在整数 $m \geqslant 1$ 以及实数 $c \geqslant 0$ 使得

$$
| \langle f, \varphi \rangle | \leqslant c \int_ {\mathrm{U}} | \partial^ {\boldsymbol {m}} \varphi | d \mu
$$

对所有 $\varphi\in\mathcal{D}(\mathrm{U})$ 成立。于是存在函数 $g\in\mathrm{L}^{\infty}(\mathrm{U})$ 使得 $f=\partial^{m}g$ 。（线性映射 $\varphi\mapsto\partial^{m}\varphi$ 在 $\mathcal{D}(\mathrm{U})$ 上是单射；设 E 是它的像；考虑 E 上把 $\partial^{m}\varphi$ 映为 $\langle f,\varphi\rangle$ 的到 C 中的线性形式，并应用哈恩–巴拿赫定理。）

**b)** 设 V 是含于 U 的相对紧开集。存在整数 $m \geqslant 1$ 以及 $c \geqslant 0$ 使得

$$
| \langle f, \varphi \rangle | \leqslant c \int_ {\mathrm{U}} | \partial^ {\boldsymbol {m}} \varphi | d \mu
$$

对所有支撑含于 V 的 $\varphi\in\mathcal{D}(\mathrm{U})$ 成立。

**c)** 对每个相对紧开集 $V \subset U$ ，存在连续函数 $g \in \mathcal{C}(V)$ 以及 $\alpha \in N^{n}$ ，使得 f 到 V 的限制等于 $\partial^{\alpha}g$。$d)$ 给出一个广义函数 $f \in \mathcal{D}'(\mathbf{R}^{n})$ 的例子，使得 f 不是 $f = \partial^{\alpha}g$ 的形式，其中 $g \in \mathcal{C}(\mathbf{R}^{n})$ 是连续函数且 $\alpha \in N^{n}$ 。

## 解答

题面的配对及 (b)–(d) 的结论可以对任意 $f\in\mathcal D'(U)$ 讨论。这里 $\partial^{\boldsymbol m}=\partial_1^m\cdots\partial_n^m$。

**(a)** 将测试函数延拓为 $\mathbb R^n$ 上的紧支撑光滑函数。任意一个坐标的微分在该空间上单射，因为沿相应直线导数为零的紧支撑函数必为零；故 $\partial^{\boldsymbol m}$ 亦单射。题设估计表明在其像上，$\partial^{\boldsymbol m}\varphi\mapsto\langle f,\varphi\rangle$ 为 $L^1$ 范数下有界的线性形式。由 Hahn–Banach 延拓，并用 $(L^1)'=L^\infty$，有 $h\in L^\infty(U)$ 使 $\langle f,\varphi\rangle=\int h\,\partial^{\boldsymbol m}\varphi$。取 $g=(-1)^{nm}h$ 即得结论。

**(b)** 在固定紧集 $\overline V$ 上，分布连续性给出 $|\langle f,\varphi\rangle|\le C\max_{|\alpha|\le r}\|\partial^\alpha\varphi\|_\infty$。取 $m>r$，把 $\varphi$ 延拓为零并在各坐标方向上逐次从固定包围盒的下端积分，使 $\partial^\alpha\varphi$ 成为 $\partial^{\boldsymbol m}\varphi$ 的 $m-\alpha_j$ 次坐标原函数。相应积分核是在固定包围盒上有界的幂次核，故每个所需的上确界都由 $C'\|\partial^{\boldsymbol m}\varphi\|_{L^1}$ 控制。由此得所求统一估计。

**(c)** 由 (a, b)，在 $V$ 上可写 $f=\partial^{\boldsymbol m}h$，其中 $h\in L^\infty(V)$。把 $h$ 延拓为零至 $\mathbb R^n$，并从各坐标的原点向相应坐标逐次积分一次。所得函数 $G(x)$ 连续，因为有界函数在随 $x$ 连续变化的有向矩形上的积分连续，且 $\partial_1\cdots\partial_n G=h$ 为分布等式。故在 $V$ 上有 $f=\partial^{\boldsymbol m+(1,\ldots,1)}G$。

**(d)** 当 $n\ge1$，取局部有限和 $f=\sum_{j\ge1}\partial_1^j\delta_{j e_1}$。在各点附近其局部阶数恰为 $j$。例如缩放一个在该点第 $j$ 个一阶坐标导数非零的测试函数，用 $j$ 次幂归一化，可使低于 $j$ 阶的各导数一致趋零，而该分布的值不趋零。连续函数的固定 $\partial^\alpha$ 在每个紧集上的分布阶至多 $|\alpha|$，故上述 $f$ 不可能具有所述形式。若把 $n=0$ 包含在约定内，则空间只有一点，(d) 无这样的反例。

---
