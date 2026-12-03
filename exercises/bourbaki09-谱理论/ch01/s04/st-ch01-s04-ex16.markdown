## 题面

在以下习题中，所考虑的代数除特别声明外均以 C 为基域。

设 A 为幺 Banach 代数，$x \in A$，k 为整数 $\geqslant 0$。设 U 为模为 1 的复数所成的集合。

**a)** 假设 $\mathrm{Sp}_{\mathrm{A}}(x)\subset\mathbf{U}$，且当 $\|\mathrm{R}(x,\lambda)\|=\mathrm{O}((1-|\lambda|)^{k})$ 趋于 1 时 $|\lambda|$。证明当 n 趋于 $\|x^{n}\|=\mathrm{O}(|n|^{k})$ 时 $\pm\infty$。（对每个 $\delta>1$，证明

$$
2 \pi \| x ^ {n} \| \leqslant \mathrm{M} \frac {\delta^ {n}}{(\delta - 1) ^ {k}} + \mathrm{M} \frac {\delta^ {- n}}{(1 - \delta^ {- 1}) ^ {k}}
$$

其中 M 与 n 和 $\delta$ 无关。当 n 趋于 $\delta = n/(n - k)$ 时取 $+\infty$；当 n 趋于 $\delta = n/(n + k)$ 时取 $-\infty$。

**b)** 假设当 n 趋于 $\|x^{n}\|=\mathrm{O}(|n|^{k})$ 时 $\pm\infty$。证明 $\operatorname{Sp}_{\mathbf{A}}(x)\subset\mathbf{U}$，且当 $\|\operatorname{R}(\lambda,x)\|=\operatorname{O}((1-|\lambda|)^{k+1})$ 趋于 1 时 $|\lambda|$。（我们有 $\varrho(x)=\varrho(x^{-1})=1$，从而 $\operatorname{Sp}_{\mathbf{A}}(x)\subset\mathbf{U}$。对 $|\lambda|<1$，

$$
\mathrm{R} (\lambda , x) = - x ^ {- 1} \left(1 + \lambda x ^ {- 1} + \lambda^ {2} x ^ {- 2} + \lambda^ {3} x ^ {- 3} + \dots\right).
$$

由此导出 $\|\mathrm{R}(\lambda,x)\|$ 的一个上界估计，并对 $|\lambda|>1$ 的情形类似地论证。

## 解答

题面两处 $O$ 估计漏了分母。a) 的适当假设是 $\|R(x,\lambda)\|=O(\bigl||\lambda|-1\bigr|^{-k})$，b) 的结论是同一量的 $-(k+1)$ 次幂上界，均在 $|\lambda|\ne1$ 且趋于 $1$ 时理解。原 b) 以 $x=1$ 已可反驳。

**a)** 当谱包含于单位圆，$x$ 可逆。由函数演算，对 $r<1<R$ 有
$$
2\pi i\,x^n
=\int_{|\lambda|=R}\lambda^nR(x,\lambda)\,d\lambda
-\int_{|\lambda|=r}\lambda^nR(x,\lambda)\,d\lambda
\quad(n\in\mathbb Z),
$$
两圆各取正向。若 $n\ge0$，内圆积分为零（其内预解式全纯）；若 $n<0$，外圆积分为零（可放大圆周，用无穷远的展开，$\lambda^{-1}$ 项不存在）。因此对 $n\ge0$ 取 $R=1+(|n|+1)^{-1}$，对 $n<0$ 取 $r=(1+(|n|+1)^{-1})^{-1}$。估计非零积分，$R^{n+1}$ 或 $r^{n+1}$ 一致有界，而到单位圆的径向距离的 $-k$ 次幂为 $O((|n|+1)^k)$，结论成立。提示中的两圆上界只需半径接近 $1$，这也是给定的预解式估计适用的范围。

**b)** 负幂的假设含 $x$ 可逆。谱半径公式给出 $\rho(x)\le1$、$\rho(x^{-1})\le1$，再由可逆谱的倒数关系得 $\operatorname{Sp}(x)\subset U$。对 $|\lambda|=r<1$，
$$
R(x,\lambda)=-\sum_{j\ge0}\lambda^j x^{-j-1},
\qquad
\sum_{j\ge0}r^j(j+1)^k=O((1-r)^{-k-1}),
$$
后一估计可由 $(j+1)^k\le k!\binom{j+k}{k}$（$k=0$ 时显然）及二项式级数得到。故内侧有正确的上界。外侧用 $R(x,\lambda)=\sum_{j\ge0}\lambda^{-j-1}x^j$ 并取 $r=|\lambda|^{-1}$，而 $1-r$ 与 $|\lambda|-1$ 在单位圆附近等价，得同一结论。

---
