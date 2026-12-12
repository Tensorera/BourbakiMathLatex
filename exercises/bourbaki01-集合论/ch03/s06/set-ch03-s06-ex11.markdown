## 题面

¶ (a) 证明序数 $\omega$ 是最小的没有前驱的序数 $>0$ ，即 $\omega$ 是不可分解的（§ 2，习题 16），并且对于每个序数 $\alpha > 0$ , $\alpha\omega$ 是最小的不可分解序数 $>\alpha$ (注意： $n\omega = \omega$ 对于每个整数 $n$ ）。由此得出

$$
(\alpha + 1) \omega = \alpha \omega \quad \text { 对   每个 } \alpha > 0.
$$

(b) 由(a)推出，一个序数不可分解当且仅当它具有如下形式 $\omega^{\beta}$ （利用第2节练习18（d）。）

## 解答

**(a)** 有限正序数都有直接前元，$\omega$ 是第一个正极限序数。它是加法不可分解的，因为两个有限序数的和仍有限。更一般地，对 $\alpha>0$，
\[
\alpha\omega=\sup_{n<\omega}\alpha n .
\]
若 $\beta,\gamma<\alpha\omega$，各自严格小于某个有限倍 $\alpha m,\alpha n$，故 $\beta+\gamma<\alpha(m+n)<\alpha\omega$，所以 $\alpha\omega$ 不可分解。反之，若不可分解的 $\delta>\alpha$，则所有 $\alpha n$ 小于 $\delta$，故 $\alpha\omega\le\delta$。这给出最小性。由于 $\alpha\le\alpha+1\le\alpha\cdot2$，乘上 $\omega$ 得两端都等于 $\alpha\omega$，故 $(\alpha+1)\omega=\alpha\omega$。这也包含 $n\omega=\omega$ 对每个正有限 $n$ 成立；$n=0$ 则为零。

**(b)** 对 $\beta$ 超限归纳，$\omega^\beta$ 均不可分解：$1$ 直接成立，后继步为 (a)，极限步由递增上确界及加法封闭性。反之对一个非零不可分解序数 $\delta$，取使 $\omega^\beta\ge\delta$ 的最小 $\beta$。若严格大于，$\beta$ 不能是极限（以前各项小于 $\delta$，上确界至多 $\delta$），也不能是零。写 $\beta=\gamma+1$，则 $\omega^\gamma<\delta<\omega^\gamma\omega$，违背 (a) 最小性。所以 $\delta=\omega^\beta$。

---
