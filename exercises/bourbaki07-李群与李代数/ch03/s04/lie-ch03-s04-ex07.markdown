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

---
