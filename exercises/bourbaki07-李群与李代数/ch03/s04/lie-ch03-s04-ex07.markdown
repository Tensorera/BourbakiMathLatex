## 题面

**第 7 题** ¶

(a) 设 $(\lambda, x) \mapsto \lambda.x$ 是 R 在 T 上的连续左作用法则. 则以下两种情形之一成立:

**(1)** 要么存在一个不动点, 且每一点的稳定子或者是 $\mathbf{R}$, 或者是 $\{0\}$ ;

**(2)** 要么存在一点, 其稳定子是 $\mathbf{R}$ 的无限离散子群, 且 $\mathbf{R}$ 在 $\mathbf{T}$ 上传递作用. (若 $\{\lambda \in \mathbf{R}|\lambda .x = x\} = \{0\}$, 则 x 的轨道同胚于 $x$$\mathbf{R}$, 并具有边界点 $\lim_{\lambda \to +\infty}\lambda .x$, 这些边界点是不动点. 若 $\{\lambda \in \mathbf{R}|\lambda .x = x\} = \mathbf{Z}a$ 且 $a\neq 0$, 则 x 的轨道同胚于 $x$$\mathbf{T}$, 且 $\mathbf{R}$ 是传递的.)

**(b)** 若 f 是 $f$$\mathbf{T}$ 到自身的同胚, k 是一个 $k$$\geqslant 1$ 的整数, 则称 $x \in \mathbf{T}$ 是 f 的周期为 k 的周期点, 如果 $k$$f$$f^k(x) = x$ 且对  有 $f^h(x) \neq x$. 在 (a) 的记号下, 令 $1 \leqslant h < k$$f_{\lambda}$ 为映射 $x \mapsto \lambda .x$ 所定义的同胚. 则 $k > 1$$f_{\lambda}$ 的周期大于 1 且等于 k 的周期点集为空或等于 $\mathbf{T}$. (若  存在周期为 $k > 1$ 的周期点, 则其稳定子不同于 $f_{\lambda}$\{0\} 和 $\mathbf{R}$, 因而 $\mathbf{R}$ 在 $\mathbf{T}$ 上传递作用, 且 $\mathbf{T}$ 的所有点都是 $k$ 的周期为 k 的周期点.)$f_{\lambda}.$

**(c)** 令 $\Omega$ 是 $e$$\mathrm{Diff}^{\infty}(\mathbf{T})$ 中 e 的一个邻域 (《可微与解析流形》, R, 15.3.8, 注 (1)). 存在整数 $k > 1$ 以及无不动点的 $f\in \Omega$, 使得 f 的周期为 k 的周期点集既非空又不等于 $k$$f$$\mathbf{T}$. (令 $p\colon \mathbf{R}\to \mathbf{T}$ 为典范映射. 令 $\rho$ 为  上的映射 $p(x) \mapsto p\left(x + \frac{2\pi}{k}\right)$. 令 $\mathbf{T}$$\mathbf{T}$$\Omega'$ 是 $e$$\text{Diff}^\infty(\mathbf{T})$ 中 e 的一个邻域, 使 $\Omega'^2 \subset \Omega$. 当 k 充分大时, $k, \rho \in \Omega'$. 另一方面, 令 $\sigma$ 是 $\mathbf{T}$ 到自身的映射, 使得 $\mathbf{T}$$\sigma(y) = y$ 对于

$$
y \notin p \left(\right] 0, \frac {2 \pi}{k} [)
$$

且当  时 $\sigma(p(x)) = p(x + \lambda(x))$, 其中$x \in \left]0, \frac{2\pi}{k}\right\}$

$$
0 <   \lambda (x) <   \frac {2 \pi}{k} - x;
$$

可以选取 $\sigma \in \Omega'$. 则 $f = \rho \circ \sigma$ 具有所要求的性质.) 根据 (b), 这样的 f 不可能属于从 $f$$\mathbf{R}$ 到 $\operatorname{Diff}^{\infty}(\mathbf{T})$ 的连续态射的像.

**(d)** 设 Y 是维数 $\geqslant1$ 的紧可微流形. $\operatorname{Diff}^{\infty}(Y)$ 的每个 e 邻域都包含一个具有如下性质的元素 h: h 不属于从 R 到 $\operatorname{Diff}^{0}(Y)$ 的任何连续态射的像. (流形 Y 包含一个形如 $T \times D$ 的开子流形, 其中 D 是 $R^{n}$ 中半径为 1 且中心为 0 的开欧氏球 ( $n = \dim Y - 1$ ). 取 $g \in \operatorname{Diff}^{\infty}(D)$, 使得 $g(0) = 0$, 当  时 $\|g(x)\| > \|x\|$, 当 $0 < \|x\| < \frac{1}{2}$ 时 $g(x) = x$, 且 g 在 $\|x\| \geqslant \frac{1}{2}$$\operatorname{Diff}^{\infty}(D)$ 中充分接近 e. 令 f 如 (e) 中, 对 <, 令 {}<$f_{i}: T \to T$ 如下定义: 对于 $x \in T$, $y \in p^{-1}(x)$, $z \in p^{-1}(f(x))$ 且 $|z - y| < \pi$, 记 $f_{i}(x) = p(ty + (1 - t)z)$. 则存在 $h \in \operatorname{Diff}^{\infty}(Y)$, 使得对 $h(x, y) = (f_{2\|x\|}(x), g(y))$$x \in T$, $y \in D$ 有 , 且对  有 $h(u) = u$; 此外, 可以选择 f 和 g, 使 h 在 $u \in Y - (T \times D)$$\operatorname{Diff}^{\infty}(Y)$ 中任意接近 e. $T \times \{0\}$ 中的点正是这样的 $y \in Y$: 当 n 趋于  时, $h^{kn}(x)$ 趋于一个不被 h 固定的点 (事实上它是周期为 k 的周期点). 因此, 每个与 h 交换的 Y 到自身的同胚都保持 $T \times \{0\}$ 不变. 然后应用 (e).

**(e)** 设 Y 是维数 $\geqslant1$ 的紧可微流形. 不存在李群 G 以及连续态射 $\operatorname{Diff}^{\infty}(Y)\to G$, $G\to\operatorname{Diff}^{0}(Y)$, 使它们的复合为 $\operatorname{Diff}^{\infty}(Y)$ 到 $\operatorname{Diff}^{0}(Y)$ 的典范嵌入. (使用 (d).)

## 解答

**(a)** 每点的稳定子是 $\mathbb R$ 的闭子群，故为 $\mathbb R$、$\{0\}$ 或 $a\mathbb Z$（$a>0$）。若为 $a\mathbb Z$，轨道映射从紧圆 $\mathbb R/a\mathbb Z$ 连续单射到 $\mathbf T$，其像必为整个圆（若漏一点，将给出圆嵌入一条实直线，矛盾）。因而作用传递。在无这种点时，若有一个自由轨道，轨道映射 $\mathbb R\to\mathbf T$ 连续单射；若覆盖整个圆会由一维域不变性成为同胚，故它遗漏一点。在去掉该点的实直线坐标中，它是严格单调的连续函数，其正、负时间极限在圆上都存在。用 $\mu\cdot(\lambda\cdot x)=(\mu+\lambda)\cdot x$ 取极限，得这些极限为全群的不动点。若没有自由轨道，则所有点都固定。因此两个情形穷尽且互斥。

**(b)** 若 $f_\lambda^k$ 固定某点而 $k>1$ 为其最小正周期，则该点的稳定子含 $k\lambda$，但不含 $\lambda$，故是非零离散子群。由 (a) 作用传递，而 $\mathbb R$ 交换，所以所有点的稳定子相同。这给出同一个最小周期 $k$。

**(c)** 令 $L=2\pi/k$，选 $k\ge2$ 足够大，使转动 $\rho:x\mapsto x+L$ 在 $\Omega'$ 中，$\Omega'$ 满足 $(\Omega')^2\subset\Omega$。在圆上选一个光滑 $\sigma$，只在弧 $(0,L)$ 内向前移动点，且把该弧映到自身。可具体取 $\sigma$ 的提升为 $x+\epsilon b(x)$，$b$ 周期光滑，在 $[0,L]$ 内部严格正，外部为零，在端点平坦；取充分小的 $\epsilon>0$ 可保证导数正、位移小于 $L-x$，且 $\sigma\in\Omega'$。令 $f=\rho\sigma$。它逐次将每个长度 $L$ 的扇区送到下一扇区。端点组成一个周期 $k$ 的轨道，而 $f^k$ 在每个扇区内部正好经历一次严格前移，故这些内部点不为周期 $k$ 的点。每次总位移在 $(0,2\pi)$，故 $f$ 无不动点。还得到以后要用的性质：每个内点在 $f^{kn}$ 下趋向其扇区右端点，端点则在这些幂下固定。由 (b)，$f$ 不能来自连续的实一参数子群。

**(d)** 若 $\dim Y\ge2$，在一个坐标球中取标准嵌入小圆及其平凡管状邻域 $\mathbf T\times D$；若维数为一，这里可直接选一个圆连通分支并在其他分支取恒等。以下先处理 $D$ 正维的情况。

取 (c) 的 $f$，其提升为 $x\mapsto x+\delta(x)$，其中 $\delta$ 周期光滑且可在 $C^\infty$ 中取任意小。令 $f_t$ 为提升 $x+(1-t)\delta(x)$ 的圆映射，$0\le t\le1$。导数是 $f$ 与恒等导数的凸组合，所以每个 $f_t$ 为微分同胚。选光滑函数 $t(y)$，在 $y=0$ 附近为零，在 $\|y\|\ge1/2$ 时为一（用 $\|y\|^2$ 的光滑截断，避免直接用在零点不光滑的范数）。再取一个光滑径向微分同胚 $g$，固定 $0$ 及 $\|y\|\ge1/2$ 的点，并把 $0<\|y\|<1/2$ 的半径严格增加而仍留在半径 $1/2$ 以内。例如取 $g(y)=(1+\epsilon b(\|y\|^2))y$，其中 $b$ 在 $[0,1/4)$ 正、在 $[1/4,\infty)$ 平坦地为零，$\epsilon$ 充分小确保径向导数正。定义
$$
h(x,y)=(f_{t(y)}(x),g(y)),
$$
超出管状邻域取恒等。它在管状边界附近为恒等，且由先逆 $g$ 再逆相应 $f_t$ 得到光滑逆。可先把 $f$ 的 $C^\infty$ 位移做小，再把 $\epsilon$ 做小；取定截断及管状坐标后，各所需的有限阶范数都趋于零，所以 $h$ 可任意接近单位。

中央圆 $\mathbf T\times\{0\}$ 可由 $h$ 本身刻画：恰是那些 $h^{kn}(u)$ 趋于一个并非 $h$ 不动点的点的 $u$。中央圆上的断言来自 (c)。邻域外及 $\|y\|\ge1/2$ 的点本来固定；若 $0<\|y\|<1/2$，迭代半径单调趋到 $1/2$（内部无非零固定半径），所以任何极限点都在 $h$ 的固定区域。维数一的情形以 (c) 在选出的圆分支定义 $h$，同一个刻画也成立。

据此，任何与 $h$ 对易的同胚均保持中央圆。若某连续一参数子群包含 $h$，其中各元均与 $h$ 对易，从而限制给出圆上的连续实作用，其某个时间映射是 $f$，与 (c) 矛盾。限制的连续性来自紧开拓扑与中央圆的紧性。这证明所求。

**(e)** 若典范嵌入分解为题给的两个连续同态，则第一同态将单位的某个邻域送入实李群 $G$ 的局部指数域。该域中每个元素都位于一个连续一参数子群上。再经第二同态，该邻域内的每个微分同胚都会位于 $\operatorname{Diff}^0(Y)$ 的连续一参数子群上，与 (d) 矛盾。

---
