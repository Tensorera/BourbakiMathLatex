## 题面

¶ (a) 设 $w(\xi)$ 是一个序数泛函符号（§2，习题17），定义于 $\xi \geqslant \alpha_0$ 且使得关系 $\alpha_0 \leqslant \xi < \xi'$ 蕴含 $w(\xi) < w(\xi')$ . 证明：如果 $\xi \geqslant \alpha_0$ ，那么 $w(\xi + \eta) \geqslant w(\xi) + \eta$ 对于每一个序数 $\eta$ （用反证法论证）。由此推出存在 $\alpha$ 使得 $w(\xi) \geqslant \xi$ 对于所有 $\xi \geqslant \alpha$ （取 $\alpha$ 为最小的不可分解序数 $\geqslant \alpha_0$ ；参见习题11 (a)）。

(b) 让 $f(\xi, \eta)$ 是§2，习题17 (b)中定义的序数泛函符号。假设关系 $\alpha_0 \leqslant \xi \leqslant \xi'$ 并且 $\alpha_0 \leqslant \eta \leqslant \eta'$ 蕴含 $g(\xi, \eta) \leqslant g(\xi', \eta')$ ，使得关系 $\alpha_0 \leqslant \xi \leqslant \xi'$ 并且 $1 \leqslant \eta \leqslant \eta'$ 蕴含 $f(\xi, \eta) \leqslant f(\xi', \eta')$ （§ 2，习题 17 (d)）。证明对于每个序数 $\beta$ 至多存在有限个序数 $\eta$ 使得方程 $f(\xi, \eta) = \beta$ 至少有一个解。（注意，如果 $\xi_1$ 是 $f(\xi, \eta_1) = \beta$ 的最小解，并且如果 $\xi_2$ 是 $f(\xi, \eta_2) = \beta$ 的最小解，则关系 $\eta_1 < \eta_2$ 蕴含 $\xi_1 > \xi_2$ .)

(c) 关于 $f$ 的一个临界序数是任意无穷序数 $\gamma > \alpha_0$ ，使得 $f(\xi, \gamma) = \gamma$ 对于所有 $\xi$ （满足 $\alpha_0 \leqslant \xi < \gamma$ ）成立. 证明一个临界序数（关于 $f$ ）没有前驱。如果存在一个集合 $A$ （由序数组成），使得 $f(\xi, \gamma) = \gamma$ 对于所有 $\xi \in A$ ，并且如果 $\gamma$ 是 $A$ 的最小上界，证明 $\gamma$ 是一个临界序数。

(d) 让 $h(\xi) = f(\xi, \xi)$ （对 $\xi \geqslant \alpha_0$ 有定义）。归纳定义 $\alpha_1 = \alpha_0 + 2$ , $\alpha_{n+1} = h(\alpha_n)$ 对于 $n \geqslant 1$ 。证明序列 $(\alpha_n)$ 的最小上界是关于 $f$ 的临界序数.

(e) 证明关于 $f$ 的每个临界序数集合的最小上界仍然是临界序数，并且每个临界序数都是不可分解的（注意 $f(\xi, \eta + 1) \geqslant \omega(\xi) + \eta \geqslant \xi + \eta$ 对于所有 $\xi \geqslant \alpha_0$ ).

## 解答

**(a)** 对 $\eta$ 超限归纳。后继步由 $w$ 严格递增，极限步则由
\[
w(\xi+\eta)\ge\sup_{\theta<\eta} w(\xi+\theta)\ge\sup_{\theta<\eta}(w(\xi)+\theta)=w(\xi)+\eta
\]
得到。取加法不可分解的 $\alpha>\alpha_0$，则 $\alpha_0+\alpha=\alpha$，所以 $w(\alpha)\ge w(\alpha_0)+\alpha\ge\alpha$。任意 $\xi\ge\alpha$ 可写 $\alpha+\eta$，再用上式。提示若把 $\alpha$ 取得等于本身不可分解的 $\alpha_0$，未必有 $w(\alpha)\ge\alpha$；可总取严格大于 $\alpha_0$ 的不可分解序数。

**(b)** 照 §2 的构造，$f$ 对第一变量非降，对第二变量正规，特别严格递增。若 $\eta_1<\eta_2$ 都有解 $\xi_1,\xi_2$，而 $\xi_1\le\xi_2$，则
$f(\xi_1,\eta_1)< f(\xi_1,\eta_2)\le f(\xi_2,\eta_2)$，矛盾，所以 $\xi_1>\xi_2$。若有无穷多个这样的 $\eta$，按序取出递增的 $\omega$ 序列，选择对应解便得到无穷严格下降的序数序列，不可能。

**(c)** 由 (a) 同样的归纳（从第二参数 $1$ 开始）有
\[
f(\xi,\eta+1)\ge w(\xi)+\eta\ge\xi+\eta
\qquad(\xi\ge\alpha_0).
\]
若临界 $\gamma=\nu+1$，因 $\gamma$ 无限且 $>\alpha_0$，有 $\nu\ge\alpha_0$ 且 $\nu$ 无限。取 $\xi=\eta=\nu$，便有 $f(\nu,\gamma)\ge \nu+\nu>\gamma$，矛盾。

反来，设 $\gamma$ 无限且 $>\alpha_0$，是题中 $A$ 的上确界。对任一 $\alpha_0\le\xi<\gamma$，取 $A$ 中不小于 $\xi$ 的 $\zeta$，单调性给 $f(\xi,\gamma)\le f(\zeta,\gamma)=\gamma$。又对每个无限 $\gamma$ 有 $f(\xi,\gamma)\ge\gamma$：上述下界先在极限参数由连续性给出，对其后继由严格递增保持，所以处处相等。若没有“无限且 $>\alpha_0$”，此反向陈述一般不真，例如 $f(\xi,\eta)=\xi\eta$、$\alpha_0=1$、$A=\{1\}$。

**(d)** 对 $\xi\ge\alpha_0+2$，$f(\xi,\xi)\ge f(\xi,2)> f(\xi,1)=w(\xi)\ge\xi$，故 $(\alpha_n)$ 严格递增，设其上确界为 $\gamma$。对 $\alpha_0\le\xi<\gamma$，充分大的 $n$ 有 $\xi\le\alpha_n$，故 $f(\xi,\alpha_n)\le f(\alpha_n,\alpha_n)=\alpha_{n+1}$。对第二变量取上确界并结合 $f(\xi,\gamma)\ge\gamma$，得到相等，故 $\gamma$ 临界。

**(e)** 非空临界序数集的上确界 $\gamma$ 对每个 $\alpha_0\le\xi<\gamma$，都有共尾多的成员 $\delta>\xi$ 满足 $f(\xi,\delta)=\delta$，由第二变量的连续性得 $f(\xi,\gamma)=\gamma$。因此上确界临界；空集上确界 $0$ 不在此结论内。对临界 $\gamma$ 的任意 $\xi,\eta<\gamma$，可先把 $\xi$ 提高到至少 $\alpha_0$。因 $\gamma$ 为极限，有 $\eta+1<\gamma$，故
\[
\xi+\eta\le f(\xi,\eta+1)< f(\xi,\gamma)=\gamma.
\]
所以 $\gamma$ 加法不可分解。

---
