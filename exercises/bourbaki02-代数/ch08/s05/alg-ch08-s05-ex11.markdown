## 题面

设 $\mathrm{P}$ 是一个有限生成投射 A-模；把它的迹理想记作 $\tau(\mathrm{P})$。

a) 证明我们有 $\tau(\mathrm{P})^2 = \tau(\mathrm{P})$ 及 $\tau(\mathrm{P})\mathrm{P} = \mathrm{P}$。

b) 证明典范映射 $\tau(\mathrm{P})\otimes_{\mathrm{A}}\mathrm{P}\to\mathrm{P}$ 是同构。

## 解答

记 $I=\tau(P)=\sum_{f\in P^*}f(P)$。取有限对偶基 $p_i,f_i$，使 $p=\sum_i f_i(p)p_i$。

**a)** 此公式表明 $IP=P$。对任意 $f:P\to A$，有 $f(p)=\sum_i f_i(p)f(p_i)\in I^2$，故 $I\subset I^2$，反向由 $I$ 是理想得到。

**b)** 乘法映射的逆为 $p\mapsto\sum_i f_i(p)\otimes p_i$。正向复合为对偶基公式。反向在单张量 $a\otimes p$ 上，先用 $f_i(ap)=af_i(p)$，再用平衡关系把 $f_i(p)$ 移到右侧，得
$$
\sum_i af_i(p)\otimes p_i=\sum_i a\otimes f_i(p)p_i=a\otimes p.
$$
因此两映射确实互逆。

---
