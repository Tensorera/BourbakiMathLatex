## 题面

设 E 是一个希尔伯特空间，u 是 E 的一个正算子。

**a)** 证明：对所有 $x \in E$，我们有

$$
\left\| u (x) \right\| ^ {2} \leqslant \| u \|. \langle u (x) | x \rangle
$$

(注意 $\langle u(x)|u(x)\rangle^2\leqslant \langle u(x)|x\rangle \langle u^2 (x)|u(x)\rangle$，见 V, p. 3, prop. 2)。

**b)** 设 M 是 E 的一个闭向量子空间，$\mathbf{M}^{\circ}$ 是它的正交补。设 $x\in \mathbf{M}$，并令 $f(x)$ 为 $\langle u(x + y)|x + y\rangle$（当 $y$ 取遍 $\mathbf{M}^{\circ}$ 时）的下确界。对每个 $\varepsilon >0$，令 $\operatorname {E}(x,\varepsilon)$ 为由所有 $y\in \mathbf{M}^{\circ}$（满足 $\langle u(x + y)|x + y\rangle \leqslant f(x) + \varepsilon$）组成的集。证明 $\operatorname {E}(x,\varepsilon)$ 是凸的，并且对所有 $z\in \mathbf{M}^{\circ}$，我们有

$$
\langle u (x + y) | z \rangle^ {2} \leqslant \varepsilon \langle u (z) | z \rangle \quad \text { for } \quad y \in \mathrm{E} (x, \varepsilon)\tag{*}
$$

(考察实变量 t 的函数 $g:t \mapsto \langle u(x + y + tz)/x + y + tz \rangle$，它在一点 $t_{0}$ 处达到其极小值，并注意 $g(t_{0}) \geqslant f(x)$ 与 $g(0) \leqslant f(x) + \varepsilon$ )。

**c)** 对每个整数 $n \geqslant 1$，取 $y_{n} \in \mathrm{E}(x, 1/n)$；证明序列 $(u(x + y_{n}))$ 趋于一个属于 M 的极限 $x_{1}$，且序列 $(\langle u(y_{n})|y_{n}\rangle)$ 有界（利用不等式 (*)，为数 $\langle u(y_{n} - y_{m})|y_{n} - y_{m}\rangle$（对 $m \geqslant n$）以及数 $|\langle u(x + y_{n})|z\rangle|$（对 $z \in M^{\circ}$）各找出一个界）。

**d)** 设 $(y_n')$ 是 $\mathbf{M}^\circ$ 中点的一个序列，使得 $\langle u(y_n' - y_m')|y_n' - y_m'\rangle$ 当 $m$ 与 $n$ 充分大时任意小，且使得序列 $(u(x + y_n'))$ 有一个极限 $x_1' \in \mathbf{M}$；

证明 $x_1' = x_1$。（令 $Q(z) = \langle u(z)|z \rangle$；首先证明数 $Q((y_p - y_p') - (y_q - y_q'))$ 一旦 $p$ 与 $q$ 充分大就任意小，并由此推出序列 $(Q(y_n - y_n'))$ 有界；利用 $\langle x_1' - x_1|y_p - y_p' \rangle = 0$（对所有 $p$）这一事实，证明序列 $(Q(y_n - y_n'))$ 趋于 0，并利用 $a$ )。

**e)** 由 $d$ ) 推出：点 $x_{1}$ 不依赖于 $y_{n} \in \mathrm{E}(x, 1/n)$ 的选取，且若置 $u_{1}(x) = x_{1}$，则 $u_{1}$ 是一个从 $\mathbf{M}$ 到其自身的线性映射。证明 $0 \leqslant \langle u_{1}(x)|x\rangle \leqslant \langle u(x)|x\rangle$ 对所有 $x \in \mathbf{M}$ 成立，因而 $u_{1}$ 连续，并且是 $\mathbf{M}$ 的一个 $\geqslant 0$ 的自同态。（注意 $\langle u(x + y_n)|y_n\rangle$ 趋于 0 且 $\langle u(x + y_n)|x + y_n\rangle$ 趋于 $f(x)$。）

**f)** 设 $p_{M}$ 是以 M 为像的正交投影算子，并令 $u_{0} = u_{1} \circ p_{M}$。我们有 $0 \leqslant u_{0} \leqslant u$，M 在 $u_{0}$ 下稳定，且 $u_{0}$ 到 $M^{\circ}$ 上的限制为零。证明 $u_{0}$ 是由所有满足 $v \geqslant 0$、$v \leqslant u$、M 在 v 下稳定且 v 到 $M^{\circ}$ 上的限制为零的自同态 v 组成的族中的最大元素。

## 解答

---
