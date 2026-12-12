## 题面

¶ (a) 证明如果 $\alpha \geqslant 2$ 并且如果 $\beta$ 没有前驱，则 $\alpha^{\beta}$ 是不可分解序数（参见§ 2，练习16 (a)）；如果 $\alpha$ 是有限的，并且如果 $\beta = \omega \gamma$ ，那么 $\alpha^{\beta} = \omega^{\gamma}$ ；若 $\alpha$ 是无限的，并且如果 $\pi$ 是最大的不可分解序数 $\leqslant \alpha$ ，那么 $\alpha^{\beta} = \pi^{\beta}$ （使用练习11）。

(b) 一个序数 $\delta$ 关于函数符号 $f(\xi, \eta) = \xi \eta$ 是临界的，当且仅当，对于每个 $\alpha$ （满足 $1 < \alpha \leqslant \delta$ ），方程 $\delta = \alpha^{\xi}$ 有解；该方程的唯一解 $\xi$ 则是不可分解的（使用练习13 (e)，以及§2的练习18 (d)）。反之，对于每个 $\alpha > 1$ 和每个不可分解序数 $\pi$ , $\alpha^{\pi}$ 是关于 $\xi \eta$ 的临界序数（利用习题13(c)）。由此推出 $\delta$ 是关于 $\xi \eta$ 的临界序数当且仅当 $\delta$ 具有形式 $\omega^{\omega^{\mu}}$ （参见习题11(b)）。

(c) 对于序数 $\varepsilon$ 要关于函数符号 $f(\xi, \eta) = \xi^{\eta}$ 是临界的——即满足 $\gamma^{\varepsilon} = \varepsilon$ 对于每一个 $\gamma$ （满足 $2 \leqslant \gamma \leqslant \varepsilon$ ）——只需 $2^{\varepsilon} = \varepsilon$ 。证明最小临界序数 $\varepsilon_0$ 关于 $\xi^{\eta}$ 是可数的（参见练习13(d)）。

## 解答

**(a)** 若 $\beta$ 为正极限序数，则给定 $s,t<\alpha^\beta$，可取 $\rho+1<\beta$ 使两者都小于 $\alpha^\rho$。于是 $s+t<\alpha^\rho\cdot2\le\alpha^{\rho+1}<\alpha^\beta$，故它不可分解；$\beta=0$ 时为 $1$。若 $2\le\alpha<\omega$，则 $\alpha^\omega=\omega$，所以 $\alpha^{\omega\gamma}=(\alpha^\omega)^\gamma=\omega^\gamma$。若 $\alpha$ 无限，最大首幂 $\pi$ 满足 $\pi\le\alpha<\pi\omega\le\pi^2$。每个极限 $\beta$ 可写 $\omega\gamma$（对 $\omega$ 作序数除法，余项为零），所以 $2\beta=\beta$。因此 $\pi^\beta\le\alpha^\beta\le(\pi^2)^\beta=\pi^\beta$。

**(b)** 对乘法的“临界”意指无限 $\delta$ 且 $\xi\delta=\delta$ 对 $1\le\xi<\delta$。由第 13 题 (e)，这样的 $\delta$ 加法不可分解，可写 $\delta=\omega^\lambda$、$\lambda>0$。对 $\rho,\theta<\lambda$，有 $\omega^\rho\omega^\theta<\omega^\rho\delta=\delta$，故 $\rho+\theta<\lambda$。于是 $\lambda=\omega^\mu$。反过来令 $\lambda=\omega^\mu$、$\delta=\omega^\lambda$。若 $\lambda=1$，$\delta=\omega$，有限正数左乘 $\omega$ 仍为 $\omega$。若 $\lambda>1$，对每个 $1\le\xi<\delta$ 取 $\rho<\lambda$ 使 $\xi<\omega^{\rho+1}$，且 $\rho+1<\lambda$。则
\[
\delta\le \xi\delta\le\omega^{\rho+1+\lambda}=\delta .
\]
这就得到所求的临界序数形式。

现验证等价的幂表示。若 $\delta=\omega^\lambda$ 如上，$\alpha=\delta$ 时指数为 $1$；$2\le\alpha<\omega$ 时取指数 $\omega\lambda$，用 (a)。若 $\omega\le\alpha<\delta$，记其首幂为 $\omega^\rho$，其中 $0<\rho<\lambda$。由 §2 第 16 题 (c) 可写 $\lambda=\rho\tau$，其中 $\tau$ 不可分解；且 $\tau$ 不能有限（所有 $\rho$ 的有限倍小于 $\lambda$）。由 (a) 得 $\alpha^\tau=\omega^{\rho\tau}=\delta$。这些指数均不可分解，且由幂函数严格递增而唯一。

反之，假设无限 $\delta$ 有所有这些幂表示。用底数 $\omega$ 得 $\delta=\omega^\lambda$。对任意 $0<\rho<\lambda$，底数 $\omega^\rho+1<\delta$。若 $\delta=(\omega^\rho+1)^\tau$ 且 $\tau$ 为后继，展成 $\omega^\rho$ 与 $1$ 的两项后得到两个都小于 $\delta$ 的正序数之和，违背 $\omega^\lambda$ 的不可分解性。因此 $\tau$ 是极限，(a) 得 $\lambda=\rho\tau\ge\rho\omega$。这迫使对任何两个小于 $\lambda$ 的序数，其和仍小于 $\lambda$（取它们较大者的两倍估计）。所以 $\lambda$ 不可分解，已证 $\delta$ 临界。

印本所称任意不可分解 $\pi$ 的 $\alpha^\pi$ 临界须排除 $\pi=1$，否则 $2^1=2$ 已反例。若 $\pi>1$，它为无限极限。底数有限时写 $\pi=\omega\tau$，$\tau$ 不可分解（$\pi=\omega$ 时 $\tau=1$，其余用 §2 第 16 题）；由 (a) $\alpha^\pi=\omega^\tau$。底数无限时 (a) 给 $\alpha^\pi=\omega^{\rho\pi}$，且 $\rho\pi$ 不可分解（同一练习 (b)）。两式都具有已经证过的临界形式。

**(c)** 临界定义中的底数范围是 $2\le\gamma<\varepsilon$；若写 $\gamma\le\varepsilon$，没有无限解，因为 $\varepsilon^\varepsilon\ge\varepsilon^2>\varepsilon$。设 $2^\varepsilon=\varepsilon$，则 $\varepsilon$ 是无限极限（有限无解，且若 $\varepsilon=\theta+1$、$\theta$ 无限，则 $2^{\theta+1}\ge\theta\cdot2>\theta+1$）。由 (a) 它加法不可分解。对 $s,t<\varepsilon$，可用某些 $2^\rho,2^\sigma$（$\rho,\sigma<\varepsilon$）从上估计，故 $st\le 2^{\rho+\sigma}<\varepsilon$。连续性于是给 $s\varepsilon=\varepsilon$ 对每个 $0<s<\varepsilon$。现在 $2\le\gamma<\varepsilon$ 时，取 $0<\eta<\varepsilon$ 使 $\gamma\le2^\eta$。便有
\[
\varepsilon=2^\varepsilon\le\gamma^\varepsilon\le2^{\eta\varepsilon}=\varepsilon.
\]
所以 $\varepsilon$ 临界，反向显然。由 $2$ 开始反复取函数 $\xi\mapsto2^\xi$，所得严格递增的可数序列的上确界是最小不动点（连续性保证是固定的，任一不动点支配所有迭代）。每项可数，因为对可数指数作归纳时只用有限积或可数上确界。故最小临界序数可数。

---
