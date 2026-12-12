## 题面

让 $\alpha$ 为一个序数 $>0$ 。一个映射 $f$ （把序数 $\alpha$ 映到自身）被称为发散的，如果对于每个序数 $\lambda_0 < \alpha$ 存在一个序数 $\mu_0 < \alpha$ 使得关系 $\mu_0 \leqslant \xi < \alpha$ 蕴含 $\lambda_0 \leqslant f(\xi) < \alpha$ (*).

(a) 让 $\varphi$ 是一个从序数 $\beta$ 到 $\alpha$ 中的严格递增映射，使得

$$
\varphi (\sup _ {\zeta <   \gamma} \zeta) = \sup _ {\zeta <   \gamma} \varphi (\zeta) \quad \text { 对   所有 } \quad \gamma <   \beta ,
$$

并且使得

$$
\sup _ {\zeta <   \beta} \varphi (\zeta) = \alpha (\dagger).
$$

那么存在一个发散映射 $f$ （从 $\alpha$ 到自身），使得 $f(\xi) < \xi$ 对于所有 $\xi$ （满足 $0 < \xi < \alpha$ ）成立，当且仅当存在一个从 $\beta$ 到自身的同类型发散映射。

(b) 从（a）可推出，存在一个从 $\omega_{\alpha}$ 到自身的发散映射，使得 $f(\xi) < \xi$ 对于所有 $\xi$ （满足 $0 < \xi < \alpha$ ）成立，当且仅当 $\omega_{\alpha}$ 的终特征是 $\omega_0$ 。 （如果 $\omega_{\alpha}$ 是一个正则序数 $> \omega_0$ ，归纳地定义一个严格递增的序列 $(\eta_n)$ 如下： $\eta_1 = 1$ ，以及 $\eta_{n+1}$ 是最小的序数 $\zeta$ 使得 $f(\xi) > \eta_n$ 对于所有 $\xi \geqslant \zeta$ .)

(c) 让 $\omega_{\overline{\alpha}}$ 是 $\omega_{\alpha}$ 的终特征（习题16）。证明，如果 $\overline{\alpha} > 0$ 并且如果 $f$ 是一个从 $\omega_{\alpha}$ 到自身的映射，使得 $f(\xi) < \zeta$ 对于所有 $\xi$ （满足 $0 < \xi < \omega_{\alpha}$ ）成立，那么存在一个序数 $\lambda_0$ 使得方程 $f(\xi) = \lambda_0$ 的解集具有基数 $\geqslant \aleph_{\overline{\alpha}}$ .

## 解答

**(a)** 共尾条件使 $\alpha,\beta$ 都为极限，且题设连续性在 $0$ 给出 $\varphi(0)=0$。区间
\[
I_\eta=[\varphi(\eta),\varphi(\eta+1))\quad(\eta<\beta)
\]
分割 $\alpha$：到极限指标时连续性保证没有空隙。若 $g:\beta\to\beta$ 发散且对正点有 $g(\eta)<\eta$，定义 $f$ 在 $I_0$ 上取零，在 $I_\eta$（$\eta>0$）上取 $\varphi(g(\eta))$。它在每个正点严格回归，而指标 $\eta$ 最终越过任意给定阈值，所以 $g$ 的发散性与 $\varphi$ 共尾性推出 $f$ 发散。反之，给这样的 $f$，令 $g(0)=0$，对 $\eta>0$ 令 $g(\eta)$ 为 $f(\varphi(\eta))$ 所在区间的指标。严格回归使 $g(\eta)<\eta$，而任取 $\theta<\beta$，足够靠后的 $\eta$ 都有 $f(\varphi(\eta))\ge\varphi(\theta)$，故 $g(\eta)\ge\theta$。所以 $g$ 发散。

**(b)** 此处严格回归条件应是 $0<\xi<\omega_\alpha$，而非 $0<\xi<\alpha$。令 $\beta=\operatorname{cf}(\omega_\alpha)$，可选从 $\beta$ 到 $\omega_\alpha$ 的严格递增连续共尾映射：取一条共尾序列，在后继步逐次超过原序列的相应项，极限步取此前的上确界（因长度 $<\beta$，上确界仍小于 $\omega_\alpha$），从零开始。按 (a) 只需在正则序数 $\beta$ 上验证。若 $\beta=\omega$，令正整数 $n$ 送到 $n-1$、零送到零即可。若 $\beta>\omega$，对假定的发散 $g$ 选严格增加的 $\eta_n$，使 $\xi\ge\eta_{n+1}$ 时 $g(\xi)>\eta_n$。正则性给 $\eta=\sup_n\eta_n<\beta$，但 $g(\eta)\ge\eta$，矛盾。若按误写的较短范围，只要 $\alpha<\omega_\alpha$，可在 $\alpha$ 及其后用恒等映射，故不会得到该判据。

**(c)** 设 $\beta=\omega_{\bar\alpha}>\omega$。把 $f$ 限制在 $\beta$ 上，它仍取值在 $\beta$ 且严格回归。若每个纤维的基数小于 $\aleph_{\bar\alpha}$，则基于 $\beta$ 的正则性，对任意 $\theta<\beta$，集合 $\{\xi<\beta:f(\xi)<\theta\}$ 是少于 $\aleph_{\bar\alpha}$ 个小集合的并，因而有界。这就使限制发散，与 (b) 中在不可数正则序数上的结论矛盾。故原函数有基数至少为 $\aleph_{\bar\alpha}$ 的纤维。

---
