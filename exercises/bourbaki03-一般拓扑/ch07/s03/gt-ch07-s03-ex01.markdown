## 题面

¶ a) 设 $(x_{k})_{1\leqslant k\leqslant m}$ 是一个实数的有限序列，满足 $|x_k|\leqslant 1$ （对 $1\leqslant k\leqslant m$ ），且 $\sum_{k = 1}^{m}x_{k} = 0$ 。证明存在一个置换 $\sigma$ ，即区间 $[1,m]$ （属于 $\mathbf{N}$ ）的一个置换，使得

$$
\left| \sum_ {k = 1} ^ {p} x _ {\sigma (k)} \right| \leqslant 1
$$

对一切 $p = 1, 2, \ldots, m$ 成立，并且该置换保持诸指标 $h$ （对它们 $x_h > 0$ ）的次序以及诸指标 $h$ （对它们 $x_h < 0$ ）的次序[即，若 $h < k$ 且 $x_h > 0$ 且 $x_k > 0$ ，则 $\sigma(h) < \sigma(k)$ ，对指标 $h$ 满足 $x_h < 0$ 者亦然]。

b) 设 $(\pmb{x}_k)_{1\leqslant k\leqslant m}$ 是点 $\pmb{x}_k = (x_{ki})_{1\leqslant i\leqslant n}$ （属于 $\mathbf{R}^n$ ）的一个有限序列，满足 $||\pmb{x}_k||\leqslant 1$ （对 $1\leqslant k\leqslant m,$ ），且 $\sum_{k = 1}^{m}\pmb{x}_k = 0.$ 证明存在一个置换 $\sigma$ ，即区间 $[1, m]$ （属于 $\mathbf{N}$ ）的一个置换，使得

$$
\left\| \sum_ {k = 1} ^ {p} x _ {\sigma (k)} \right\| \leqslant 5 ^ {(n - 1) / 2} \text { for   all } p = 1, 2, \dots , m.
$$

[对 $n$ 用归纳法证明，把 $\mathbf{R}^n$ 看作乘积 $\mathbf{R}^{n-1} \times \mathbf{R}$ ，并令 $x_k = (x_k', x_{kn})$ ，其中 $x_k' \in \mathbf{R}^{n-1}$ 。取一个子集 $\mathbf{H}$ ，即区间 [1, m] （属于 N ）的一个子集，使 $\left\|\sum_{k\in H}x_{k}\right\|$ 达到最大；借助一个旋转，化归为 $\sum_{k\in H}x_{k}'=0$ 的情形，并证明此时必有 $x_{kn}\geqslant0$ （对 $k\in H$ ）且 $x_{kn}\leqslant0$ （对 $k\notin H$ ）；然后利用 a) 与归纳假设。]

c) 设 $(\pmb{x}_k)_{1 \leqslant k \leqslant m}$ 是 $\mathbf{R}^n$ 的点的一个有限序列，满足 $||\pmb{x}_k|| \leqslant 1$ （对 $1 \leqslant k \leqslant m$ ），且 $\left\| \sum_{k=1}^{m} \pmb{x}_k \right\| = a > 0$ 。证明存在一个置换 $\sigma$ ，即区间 $[1, m]$ （属于 $\mathbf{N}$ ）的一个置换，使得

$$
\left\| \sum_ {k = 1} ^ {p} x _ {\sigma (k)} \right\| \leqslant (a + 1) 5 ^ {(n - 1) / 2}
$$

对一切 $p$ （满足 $1 \leqslant p \leqslant m$ ）成立[化归为情形 $b$。]

## 解答

**(a)** 按输出顺序记排列为 $\sigma(1),\ldots,\sigma(m)$，保持符号组内原次序的条件应是 $\sigma^{-1}(h)<\sigma^{-1}(k)$。部分和为正时取下一未用负项，为负时取下一未用正项，为零时可任取某符号组的下一项。若部分和非零，余项总和是其相反数，故所需符号必尚存在。符号相反且新项绝对值 $\le1$，添加后部分和仍在 $[-1,1]$。零项可任意插入，因而得到所求次序。

若同时按题面读 $\sigma(h)<\sigma(k)$ 和 $x_{\sigma(k)}$，该字面结论不成立。取前四项全为 $-1$、后四项全为 $+1$。要使各部分和在 $[-1,1]$，每一对连续项 $(1,2),(3,4),(5,6),(7,8)$ 必异号。题面却要求 $\sigma(1)<\sigma(2)<\sigma(3)<\sigma(4)$，于是其对应项的符号至多由负到正变一次，不能使头两对都异号。

**(b)** 用欧氏范数，对 $n$ 归纳，$n=1$ 已证。取使 $v=\sum_{k\in H}x_k$ 的范数最大的子集 $H$。若 $\|v\|=0$，每个 $x_k=0$，结论显然。否则旋转使 $v=(0,\|v\|)$，分解 $x_k=(x_k',t_k)$。$k\in H$ 时 $t_k\ge0$，否则删掉该项会使和的最后坐标大于 $\|v\|$，违反极大性。$k\notin H$ 时同理有 $t_k\le0$。两组的水平投影分别和为零，且各投影范数 $\le1$。分别用归纳假设排列两组，使各自的水平部分和范数 $\le C_{n-1}=5^{(n-2)/2}$。

保持两组内现有次序，按 (a) 的规则合并，以控制最后坐标的部分和。组内可能夹零项，只需在需要该组下一严格非零项时先取它前面的零项；若一组余下全零，也可依次取完。故每步的最后坐标绝对值 $\le1$，而水平和为两组各自前缀和的和，范数 $\le2C_{n-1}$。于是全范数 $\le(4C_{n-1}^2+1)^{1/2}\le\sqrt5\,C_{n-1}$。

**(c)** 令 $S=\sum_kx_k$，$l=\lceil a\rceil$。补入 $l$ 个同向量 $-S/l$，其范数 $\le1$，使总和为零。用 (b) 排列再删除补项。每个保留下来的前缀可与删除前的某个前缀相比，差是若干补项之和，其范数至多 $a$。因此所求界为 $C_n+a\le(a+1)C_n$。

---
