## 题面

**第 21 题**

设 K 为域，v 为 K 上的离散赋值，A 为 v 的环，$\pi$ 为 v 的统一化元，k 为 v 的剩余域。

**(a)** 令 P、R 为 A[X] 中的两个多项式，P 为首一，并假设：(1) ，其中 $\deg(R) < h \cdot \deg(P)$ 为整数；(2) P 在 k$h \geqslant 1$$\overline{P}$[X] 中的典范像  不可约。证明若多项式  在 $Q = P^{h} + \pi R$ 中可约，则必有 h $\widehat{K}[X]$> 1，且 R 在 k$\overline{P}$$\overline{R}$[X] 中的典范像  被  整除。推出：给定首一不可约多项式  及整数 $r(X) \in k[X]$，存在首一不可约可分多项式 $h \geqslant 1$，使得其典范像 $Q \in A[X]$ 等于 $\overline{Q}$。$r^{h}$。

**(b)** 设  为 k 的次数 m 的代数扩张，h 为整数 $k' = k(\alpha)$。证明存在 K 的次数 hm 的代数扩张 L，使得 L 上除等价外只有一个延拓 v 的赋值 $k$$m$$h$$\geqslant 1$，且 $L$$K$$hm$$v'$、$L$$v$$e(v'/v) = h$，并且 $f(v'/v) = m$ 的剩余域同构于 $v'$（使用 (a)）。$k'$（使用 (a)）。

## 解答

**(a)** 若 $Q$ 在 $\widehat K$ 上可约，因估值环整闭，首一因子可取整系数。其约化必分别为 $\overline P^u$、$\overline P^{h-u}$，$0<u<h$（首一因子的次数在约化中不降）。故 $h>1$，并可写两因子为 $P^u+\pi S$、$P^{h-u}+\pi T$，其中 $S,T$ 在完备赋值环上整系数。比较乘积，再模 $\pi$，得到 $\bar R=\bar P^u\bar T+\bar P^{h-u}\bar S$，为 $\bar P$ 倍数。

给定 $r$，任取首一提升 $P$。若 $(P^h)'\ne0$，取 $R=1$；若导数为零，取 $R=1+\pi X$，此时 $h\deg P>1$，并且 $Q'=\pi^2\ne0$。两种情形 $\bar R=1$，并符合次数条件，因此 $Q$ 在 $\widehat K$ 上不可约，也在 $K$ 上不可约可分，约化正是 $r^h$。

**(b)** 对 $\alpha$ 的最小多项式 $r$ 使用 (a)，取 $L=K(z)$，其中 $z$ 是 $Q$ 的一根。$[L:K]=hm$。由于 $\widehat K[X]/Q$ 是域且 $\widehat K$ Hensel，$L$ 上延拓唯一：任何延拓完备化后给出 $\widehat K[X]/Q$ 的赋值，反之可限制回 $L$。在延拓下 $z$ 整数，$\bar z$ 的最小多项式为 $r$。因 $R(z)$ 为单位，$P(z)^h=-\pi R(z)$ 给出值为 $1/h$ 的元（归一化 $v(\pi)=1$）。于是 $f\ge m$、$e\ge h$；由基本不等式及 $[L:K]=hm$，恰有 $f=m,e=h$，而剩余域正为 $k(\bar z)\simeq k'$。

---
