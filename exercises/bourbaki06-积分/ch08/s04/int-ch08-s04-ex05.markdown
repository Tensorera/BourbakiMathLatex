## 题面

设 G 为在无穷处可数的局部紧群，β 为 G 上的一个左 Haar 测度，$a \in R_{+}^{*}$ ，且 $(\nu_{u})_{0 \leqslant u \leqslant a}$ 为 G 上满足下列条件的一族正测度：

**(i)** $\nu_0 = \varepsilon_e$ ；$\nu_{u + v} = \nu_u * \nu_v$ （若 $u + v \leqslant a$ ）；$\nu_u = \stackrel{\vee}{\nu}_u$ ；

**(ii)** 对 $0 < u \leqslant a$ ，$\nu_{u} = f_{u} \cdot \beta$ ，其中 $f_{u} \geqslant 0$ 是下半连续的；

**(iii)** $\nu_{u}$ 是 $u$ 的一个淡连续函数。

**a)** 设 $f \in \mathcal{K}_{+}(\mathrm{G})$ 。证明对 $0 < u \leqslant a$ ，

$$
\int \left(f _ {u / 2} * f\right) (z) ^ {2} d \beta (z) = \int f (x) \left(f _ {u} * f\right) (x) d \beta (x).\tag{1}
$$

**b)** 设 $f \in \mathcal{K}(\mathbf{G})$ 。证明 $f_{u/2} * f$ 有 $\beta$ -可积的平方（对 $0 < u \leqslant a$ ），且 (1) 仍成立。

**c)** 设 $f \in \mathcal{H}(\mathrm{G})$ 满足 $\nu_{a} * f = 0$ 。证明 $f = 0$ 。（有 $\nu_{a/2^n} * f = 0$ 对每个整数 $n > 0$ （由 $b$ )），故由 §3, No. 3 的注 1 得 $f = 0$ 。）

**d)** 设 $\nu \in \mathcal{C}'(\mathrm{G})$ 满足 $\nu_{a} * \nu = 0$ 。证明 $\nu = 0$ 。（正则化 $\nu$ （用 $\mathcal{H}(\mathrm{G})$ 中的函数）并应用 $c$ ）。）

## 解答

按本章的记号，题中的 $\mathcal H(G)$ 取为 $\mathcal K(G)$，即紧支承连续函数。写 $T_v f(x)=\int f(s^{-1}x)\,d\nu_v(s)$，对紧支承 $f$，这个积分对每个 $x$ 有限且定义连续函数，因为 $x$ 在紧邻域内时 $s$ 的积分范围可限制到一个共同紧集。在密度的记号下 $T_v f=f_v*f$。

**a)** 令 $\eta=\nu_{u/2}$。对非负 $f$ 展开 $\int (T_{u/2}f)^2\,d\beta$ 并用 Tonelli。对于两个平移参数 $s,t$，换元 $z=sx$ 得
$$
\int f(s^{-1}z)f(t^{-1}z)\,d\beta(z)
=\int f(x)f(t^{-1}sx)\,d\beta(x).
$$
由 $\check\eta=\eta$ 和 $\eta*\eta=\nu_u$，积分中的参数 $s^{-1}t$ 按 $\nu_u$ 分布。故得 (1)，右端有限，因为 $f$ 支承紧且 $T_u f$ 连续。

**b)** 对实函数应用 **a)** 于 $|f|$，知所有展开式绝对可积，故同样的换元及 Fubini 给 (1)。复值函数所对应的公式为 $\int |T_{u/2}f|^2\,d\beta=\int \bar f\, T_u f\,d\beta$，由同样的展开得到。

**c)** 若 $T_a f=0$，由 **b)** 得 $T_{a/2}f=0$ 几乎处处，而其连续性与 Haar 全支承性给出处处为零。反复二分得到 $T_{a/2^n}f=0$。对固定 $x$，$s\mapsto f(s^{-1}x)$ 紧支承连续，由 $\nu_{a/2^n}\to\varepsilon_e$ 的淡收敛，得 $T_{a/2^n}f(x)\to f(x)$。故 $f=0$。

**d)** 对任意 $f\in\mathcal K(G)$，函数 $\nu*f$ 紧支承连续。因 $\nu$ 与 $f$ 紧支承，结合律为 $\nu_a*(\nu*f)=(\nu_a*\nu)*f=0$（对每个紧支承测试，绝对积分只取到各因子的紧部分）。由 **c)** 得 $\nu*f=0$。在单位元求值便得 $\int f(s^{-1})\,d\nu(s)=0$ 对所有 $f$ 成立，所以 $\nu=0$。

---
