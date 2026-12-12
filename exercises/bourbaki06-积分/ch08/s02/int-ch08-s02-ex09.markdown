## 题面

设 $G$ 为局部紧群，$\mu$ 为 $G$ 上的一个左 Haar 测度，$f$ 为一个 $\mu$ -可积函数。设 $\mathfrak{B}$ 为由 $\mu$ -可积的、测度 $> 0$ 的集组成、以 $e$ 为极限的一个滤基。对每个 $B \in \mathfrak{B}$ ，令 $f_{\mathrm{B}}(t) = \frac{1}{\mu(\mathrm{B})} \int_{\mathrm{B}} f(st) d\mu(s)$ 。证明：对每个可积子集 $A$ （$G$ 的），有 $\lim_{\mathfrak{B}} \int_{A} f_{\mathrm{B}}(t) d\mu(t) = \int_{A} f(t) d\mu(t)$ 。

## 解答

左不变性与 Fubini 定理给出 $f_B$ 几乎处处有定义，且 $\|f_B\|_1\le\|f\|_1$。更具体地，
$$
\|f_B-f\|_1\le \frac1{\mu(B)}\int_B \|f(s\cdot)-f\|_1\,d\mu(s).
$$
左平移在 $L^1$ 中连续，所以对每个 $\epsilon>0$，在充分小的单位邻域中被积量一致小于 $\epsilon$。滤基最终位于该邻域，故 $f_B\to f$ 于 $L^1$，积分在每个 $A$ 上收敛。

---
