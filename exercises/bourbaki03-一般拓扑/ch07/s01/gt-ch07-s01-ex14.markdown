## 题面

设 $\varphi: \mathbf{R} \to \mathbf{T}$ 是典范同态；设 $\theta$ 是 $\mathbf{T}$ 中一个无限阶的元素，又设 $\theta_0$ 是使 $\varphi(\theta_0) = \theta$ 的（无理）实数。对每个整数 $n > 0$ ，设 $\mathbf{S}_n$ 是形如 $k\theta$ 的元素（属于 $\mathbf{T}$ ，且 $\mathbf{i} \leqslant k \leqslant n$ ）所成的集，又对每个区间 $\mathbf{I}$ （$\mathbf{R}$ 的），设 $\mathrm{N}(\mathbf{I}, n)$ 是集 $\mathbf{I} \cap \overline{\varphi}^1(\mathbf{S}_n)$ 的元素个数。

a) 若取 $\mathbf{I} = [\mathrm{o},\theta_0[$ ，证明 $\mathrm{N(I,n)} = [n\theta_0]$ [注意，此时 $\mathrm{N(I,n)}$ 是如下整数对 $(x,y)$ 的个数：$\mathrm{i}\leqslant y\leqslant n$ 且 $x\leqslant y\theta_0 < x + \theta_0]$ 。

b) 更一般地，若取 $\mathbf{I} = [\mathrm{o}, m\theta_0[, m$ 为整数，则有 $m. [(n - m)\theta_0] \leqslant \mathrm{N}(\mathrm{I}, n) \leqslant m. [n\theta_0]$ （同样的方法）。

c) 由此推出：若 I 是任意区间，则数 $\mathrm{N}(\mathrm{I}, n)/n$ 当 $n \to +\infty$ 时趋于一个等于 I 的长度的极限。（先对形如 $[m\theta_{0} + a, m'\theta_{0} + a']$ 的 I 证明该结果，其中 $m, m', a$ 与 $a'$ 是整数，利用 b)；然后用形如 $m\theta_{0} + a$ 的数逼近 I 的端点，过渡到一般情形。）[“序列 $(k\theta) \mod 1$ 的均分”。]

## 解答

以下先取正的无理代表 $\theta_0$（通常可取 $0<\theta_0<1$）。若任取负代表，(a)、(b) 所写的从 $0$ 到正向端点的半开区间与计数公式不相容，应先改选正代表。

**(a)** 由于 $\theta_0$ 无理，各 $y\theta_0\bmod\mathbf Z$（$1\le y\le n$）不同。对固定 $y$，落入 $[0,\theta_0)$ 的代表可写为 $y\theta_0-x$，其中 $x\in\mathbf Z$ 且 $(y-1)\theta_0<x\le y\theta_0$。代表数是 $\lfloor y\theta_0\rfloor-\lfloor(y-1)\theta_0\rfloor$。求和望远镜消去即得 $\lfloor n\theta_0\rfloor$。

**(b)** 设 $m\ge1$。把区间分成 $[j\theta_0,(j+1)\theta_0)$，$0\le j<m$。在第 $j$ 段减去 $j\theta_0$，同 (a) 计算，指标变成 $1-j\le y\le n-j$，故精确式为
\[
N([0,m\theta_0),n)=
\sum_{j=0}^{m-1}\big(\lfloor(n-j)\theta_0\rfloor-\lfloor-j\theta_0\rfloor\big).
\]
每一项与 $n\theta_0$ 的差的绝对值小于 $1$，因此总误差小于 $m$。题面上界 $m\lfloor n\theta_0\rfloor$ 不总成立。例如 $m=2,n=3$，取任一位于 $(3/5,5/8)$ 的无理 $\theta_0$，则精确式的两项为 $1,2$，而题给上界等于 $2$。可统一用 $m\lfloor n\theta_0\rfloor$ 和 $m\lceil n\theta_0\rceil$ 作下、上界。

**(c)** 记 $F_n(t)$ 为从 $0$ 到 $t$ 的有向计数，$t\ge0$ 时取 $N([0,t),n)$，$t<0$ 时取 $-N([t,0),n)$。整数平移保持计数且每单位长度的半开区间恰含 $n$ 个代表，故 $F_n(t+a)=F_n(t)+na$（$a\in\mathbf Z$）。由 (b)，$F_n(m\theta_0)/n\to m\theta_0$ 对 $m\ge0$ 成立。若 $m<0$，将 $[m\theta_0,0)$ 平移到 $[0,-m\theta_0)$；对应的整数指标只首尾改变有限个，每个指标在固定长度区间中的代表数有一致有限上界，故只差 $O(1)$，仍得同一极限。于是 $F_n(t)/n\to t$ 对 $t\in\mathbf Z+\mathbf Z\theta_0$ 成立。

该加法群由第 10 题有任意小的非零正元素，其整数倍可任意逼近任何实数，因此稠密。用群中端点从内外夹住任意有限区间，再用半开区间计数等于两个 $F_n$ 值之差，得到归一化计数趋于区间长度。单独端点至多改变两个计数，不影响极限。若区间无界，则任一个剩余类已有无穷多个代表落入其中，与扩充意义下长度为 $+\infty$ 一致。

---
