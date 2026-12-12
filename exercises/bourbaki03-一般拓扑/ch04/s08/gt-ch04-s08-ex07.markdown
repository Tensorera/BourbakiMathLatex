## 题面

¶ * 设 $(\varepsilon_n)_{n \geqslant 0}$ 是一个每项为 1 或 --- 1 的数的序列。试证：实数

$$
x _ {n} = \varepsilon_ {0} \sqrt {2 + \varepsilon_ {1} \sqrt {2 + \varepsilon_ {2} \sqrt {2 + \cdots + \varepsilon_ {n} \sqrt {2}}}}
$$

有定义且等于

$$
2 \sin \left(\frac {\pi}{4} \sum_ {k = 0} ^ {n} \frac {\varepsilon_ {0} \varepsilon_ {1} \dots \varepsilon_ {k}}{2 ^ {k}}\right).
$$

由此推出：$\lim_{n\to \infty}x_n$ 存在，且对每个实数 $x$ （满足 $-2\leqslant x\leqslant 2$ ），存在一个序列 $(\varepsilon_n)$ ，使得 $x$ 等于相应序列 $(x_{n})$ 的极限。对哪些 $x$ 的值序列 $(\varepsilon_n)$ 是唯一的？对哪些 $x$ 的值它是周期的？（见习题 3）。*

## 解答

若 $|\theta|\le\pi/2$，则
\[
\sqrt{2+2\sin\theta}=2\sin(\pi/4+\theta/2).
\]
最内层有 $\varepsilon_n\sqrt2=2\sin(\varepsilon_n\pi/4)$，逐层应用上式，再利用正弦为奇函数，即得题中的角度公式。每一步角度仍在 $[-\pi/2,\pi/2]$，所以每个根式有定义。

令 $\delta_k=\prod_{i=0}^k\varepsilon_i$，$b_k=(1+\delta_k)/2$。变换 $\varepsilon\leftrightarrow(b_k)$ 是双射，因为 $\varepsilon_0=\delta_0$、$\varepsilon_k=\delta_k\delta_{k-1}$。若 $y=\sum_{k\ge0} b_k2^{-k-1}$，则有限根式的极限为
\[
x=2\sin\bigl(\pi(y-\tfrac12)\bigr).
\]
该函数将 $[0,1]$ 严格递增地映到 $[-2,2]$，二进制展开故给出每个 $x$。两个端点的符号序列唯一。对内部点，等价地写 $y=\tfrac12+\pi^{-1}\arcsin(x/2)$，当且仅当 $y$ 不是二进有理数时序列唯一。内部二进有理数恰有两种展开。

同第 3 题，周期指最终周期。若 $(\delta_k)$ 最终周期，则 $\varepsilon_k=\delta_k\delta_{k-1}$ 最终周期。若 $(\varepsilon_k)$ 最终有周期 $r$，每个周期的符号乘积为定值 $\pm1$，于是 $(\delta_k)$ 最终有周期 $2r$。故最终周期恰等价于 $y$ 有理，两种可能的二进表示均适用。

---
