## 题面

给定一个序数 $\alpha_0$ ，一个项 $f(\xi)$ 被称为（关于 $\xi$ 的）序数函数符号，定义于 $\xi \geqslant \alpha_0$ ，如果关系“ $\xi$ 是序数且 $\xi \geqslant \alpha_0$ ”蕴含关系“ $f(\xi)$ 是一个序数”； $f(\xi)$ 被称为正规的，如果关系 $\alpha_0 \leqslant \xi < \eta$ 蕴含 $f(\xi) < f(\eta)$ 并且，如果对于每个族 $(\xi_t)_{t \in I}$ （由序数 $\geqslant \alpha_0$ 组成），我们有 $\sup_{t \in I} f(\xi_t) = f(\sup_{t \in I} \xi_t)$ （参见练习 14 (d)）。

(a) 证明：对于每个序数 $\alpha > 0$ , $\alpha + \xi$ 和 $\alpha\xi$ 是为 $\xi \geqslant 0$ 定义的正规函数符号（利用练习 15 (f)）。

(b) 让 $w(\xi)$ 是一个定义在 $\xi \geqslant \alpha_0$ 上的序数函数符号，使得 $w(\xi) \geqslant \xi$ 并且使得 $\alpha_0 \leqslant \xi < \eta$ 蕴含 $w(\xi) < w(\eta)$ 。又设 $g(\xi, \eta)$ 是一个项，使得关系“ $\xi$ 和 $\eta$ 是序数 $\geqslant \alpha_0$ ”蕴含关系“ $g(\xi, \eta)$ 是一个序数，使得 $g(\xi, \eta) > \xi$ ''.

定义一个项 $f(\xi, \eta)$ ，具有以下性质：(1) 对每个序数 $\xi \geqslant \alpha_0$ , $f(\xi, 1) = w(\xi)$ ；(2) 对每个序数 $\xi \geqslant \alpha_0$ 以及每个序数 $\eta > 1$ , $f(\xi, \eta) = \sup_{0 < \zeta < \eta} g(f(\xi, \zeta), \xi)$ （使用第2节中的准则C60）。证明若 $f_1(\xi, \eta)$ 是另一个具有这两个性质的项，则 $f(\xi, \eta) = f_1(\xi, \eta)$ 对于所有 $\xi \geqslant \alpha_0$ 以及所有 $\eta \geqslant 1$ 。证明对每个序数 $\xi \geqslant \alpha_0$ , $f(\xi, \eta)$ 是关于 $\eta$ 的正规函数符号（对所有 $\eta \geqslant 1$ 有定义）。证明 $f(\xi, \eta) \geqslant \xi$ 对于所有 $\eta \geqslant 1$ 并且 $\xi \geqslant \alpha_0$ ，以及 $f(\xi, \eta) \geqslant \eta$ 对于所有 $\xi \geqslant \sup (\alpha_0, 1)$ 和 $\eta \geqslant 1$ 。此外，对每一对序数 $(\alpha, \beta)$ ，使得 $\alpha > 0$ , $\alpha \geqslant \alpha_0$ ，以及 $\beta \geqslant w(\alpha)$ ，存在唯一一个序数 $\xi$ 使得

$$
f (\alpha , \xi) \leqslant \beta <   f (\alpha , \xi + 1),
$$

并且我们有 $\xi \leqslant \beta$ .

(c) 如果我们取 $\alpha_0 = 0$ , $w(\xi) = \xi + 1$ , $g(\xi, \eta) = \xi + 1$ ，那么 $f(\xi, \eta) = \xi + \eta$ 。如果我们取 $\alpha_0 = 1$ , $w(\xi) = \xi$ , $g(\xi, \eta) = \xi + \eta$ ，那么 $f(\xi, \eta) = \xi \eta$ .

(d) 证明：如果关系 $\alpha_0 \leqslant \xi \leqslant \xi'$ , $\alpha_0 \leqslant \eta \leqslant \eta'$ 蕴含 $g(\xi, \eta) \leqslant g(\xi', \eta')$ ，则关系 $\alpha_0 \leqslant \xi \leqslant \xi'$ , $1 \leqslant \eta \leqslant \eta'$ 蕴含 $f(\xi, \eta) \leqslant f(\xi', \eta')$ 。如果关系 $\alpha_0 \leqslant \xi \leqslant \xi'$ , $\alpha_0 \leqslant \eta < \eta'$ 蕴含 $g(\xi, \eta) < g(\xi, \eta')$ 并且 $g(\xi, \eta) \leqslant g(\xi', \eta)$ ，则关系 $\alpha_0 \leqslant \xi < \xi'$ 并且 $\eta \geqslant 0$ 蕴含 $f(\xi, \eta + 1) < f(\xi', \eta + 1)$ .

(e) 假设 $w(\xi) = \xi$ 并且关系 $\alpha_0 \leqslant \xi \leqslant \xi'$ , $\alpha_0 \leqslant \eta < \eta'$ 蕴含 $g(\xi, \eta) < g(\xi, \eta')$ 并且 $g(\xi, \eta) \leqslant g(\xi', \eta)$ 。进一步假设，对于每个 $\xi \geqslant \alpha_0$ , $g(\xi, \eta)$ 是关于 $\eta$ 的正规函数符号（定义于 $\eta \geqslant \alpha_0$ ），并且，每当 $\xi \geqslant \alpha_0$ , $\eta \geqslant \alpha_0$ ，以及 $\zeta \geqslant \alpha_0$ 时，我们有结合性关系

$$
g (g (\xi , \eta), \zeta) = g (\xi , g (\eta , \zeta)).
$$

证明：如果 $\xi \geqslant \alpha_0$ , $\eta \geqslant 1$ ，以及 $\zeta \geqslant 1$ ，那么

$$
g (f (\xi , \eta), f (\xi , \zeta)) = f (\xi , \eta + \zeta)
$$

（ $g$ 关于 $f$ 的“分配性”）且

$$
f (f (\xi , \eta), \zeta) = f (\xi , \eta \zeta)
$$

（ $f$ 的“结合性”）。

## 解答

题中的保上确界条件应针对非空族。若包含空族，(a) 的 $\alpha+\xi$ 就不满足条件，因为在 $0$ 取值为 $\alpha>0$，而空族值的上确界是 $0$。以下使用非空族的条件。

**(a)** 习题 15 给出固定左项的严格递增性（乘法左项要求 $\alpha>0$）。在非零极限 $\lambda$ 处，$\alpha+\lambda$ 是各 $\alpha+\eta$（$\eta<\lambda$）代表始段的并；$\alpha\lambda$ 同理，由取越来越多的块得到。故两者在极限处连续。严格递增且在非零极限处连续的序数函数保任意非空族的上确界：若该族有最大元直接成立，否则它在其极限上确界中共尾。

**(b)** 固定 $\xi\ge\alpha_0$，在正序数上用超限递归定义
$$
f(\xi,1)=w(\xi),\qquad
f(\xi,\eta)=\sup_{0<\zeta<\eta}g(f(\xi,\zeta),\xi)\quad(\eta>1).
$$
每一步是对一个序数集合取上确界，且结果至少为 $\xi$，所以所有调用均在给定域中。\(\mathrm{C60}\) 给出一致的函数符号，或者在每个初段上递归再按一致性拼合。唯一性也由超限归纳直接得到。对 $0<\zeta<\eta$，定义给出 $f(\xi,\eta)\ge g(f(\xi,\zeta),\xi)>f(\xi,\zeta)$。在后继处，所有较早的候选值都不超过 $f(\xi,\eta)$，因而有
$$
f(\xi,\eta+1)=g(f(\xi,\eta),\xi).
$$
在非零极限处，用此后继公式把原上确界改写为此前 $f$ 值的上确界。于是函数关于第二变量正规。$f(\xi,\eta)\ge\xi$ 来自初值和递增性。若 $\xi\ge\max(1,\alpha_0)$，由 $f(\xi,1)\ge1$、后继处严格递增和极限处连续，超限归纳给出 $f(\xi,\eta)\ge\eta$。

给定题中的 $\alpha,\beta$，令 $S=\{\eta\ge1:f(\alpha,\eta)\le\beta\}$。由初值它非空，由上述界它包含于 $\beta+1$。令 $\eta_0=\sup S$，正则性给出 $f(\alpha,\eta_0)\le\beta$，所以 $\eta_0$ 为 $S$ 的最大元，且 $f(\alpha,\eta_0+1)>\beta$。严格递增给出唯一性，亦有 $\eta_0\le\beta$。

**(c)** 第一种数据下，$\xi+\eta$ 的初值为 $\xi+1$，后继一步加 $1$，极限处连续，故由 (b) 的唯一性就是所求。第二种数据下 $\xi\eta$ 初值为 $\xi$，后继时加 $\xi$，极限处连续，亦由唯一性得结论。

**(d)** 若 $g$ 两变量均递增，固定 $\xi\le\xi'$，对 $\eta$ 归纳。初值由 $w$，后继由后继公式和 $g$ 的单调性，极限对不等式取上确界。因此 $f(\xi,\eta)\le f(\xi',\eta)$；再用关于第二变量递增得两参数同时递增。若 $g$ 还在第二变量严格递增，则当 $\xi<\xi'$ 且 $\eta\ge1$，
$$
g(f(\xi,\eta),\xi)\le g(f(\xi',\eta),\xi)
 <g(f(\xi',\eta),\xi').
$$
这是所求的后继严格不等式。$\eta=0$ 的结论由 $w$ 严格递增给出。

**(e)** 固定 $\xi,\eta$，对 $\zeta$ 作超限归纳。$\zeta=1$ 时第一式是后继公式，因为 $f(\xi,1)=\xi$。后继步骤用 $g$ 的结合律：
$$
g\big(f(\xi,\eta),g(f(\xi,\zeta),\xi)\big)
=g\big(g(f(\xi,\eta),f(\xi,\zeta)),\xi\big)
=f(\xi,\eta+\zeta+1).
$$
极限步骤用 $f$ 及 $g$ 关于第二变量的连续性，并用序数加法在右变量的连续性。故第一式成立。第二式同样对 $\zeta$ 归纳。初始 $\zeta=1$ 显然；后继时由第一式，
$$
g\big(f(f(\xi,\eta),\zeta),f(\xi,\eta)\big)
=g\big(f(\xi,\eta\zeta),f(\xi,\eta)\big)
=f(\xi,\eta\zeta+\eta).
$$
极限用 $f$ 的正规性和序数乘法的右连续性，得到 $f(\xi,\eta(\zeta+1))$ 及极限上的相应等式。

---
