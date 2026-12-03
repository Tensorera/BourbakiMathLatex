## 题面

设 $n \geqslant 1$ 为整数。用 $S(n)$ 表示满足下列条件的最大整数 $k \geqslant 0$：对每个集合 $X$（由 $n$ 个实数组成），存在子集 $Y \subset X$（基数为 $k$），使方程 $x + y = z$ 在 $Y$ 中无解。于是 $S(n) \leqslant n$。

**a)** 证明极限

$$
\sigma = \lim _ {n \to + \infty} \frac {\mathrm{S} (n)}{n}
$$

存在。

**b)** 证明 $\sigma \leqslant 2 / 5$。

**c)** 证明 $\sigma \geqslant 1 / 3$。

（可以证明 $\sigma = 1/3$，参见 S. EBERHARD, B. GREEN, F. MANNERS, Sets of integers with no large sum-free subset, Annals of Mathematics 180 (2014), 621--652。）

## 解答

**a)** 记 $\widetilde S(n)$ 为将全集限制到非零实数后得到的相应数。分别取实现 $\widetilde S(m)$ 和 $\widetilde S(n)$ 的集合，把一块乘以适当非零标量使两块不相交。缩放保持各自的和式，任何并集的无和子集分别和两块相交，大小至多 $\widetilde S(m)+\widetilde S(n)$，故 $\widetilde S$ 次可加。零不能进入无和集，故 $\widetilde S(n-1)\le S(n)\le \widetilde S(n)$。由 Fekete 引理，两侧除以 $n$ 后同趋于 $\inf_{k\ge1}\widetilde S(k)/k$。

**b)** 题注所引原论文的定理 1.1 对任意 $\epsilon>0$ 给出一个有限正整数集 $A$，其中最大的无和子集至多有 $(1/3+\epsilon)|A|$ 个元素。代入 a) 的下确界公式得 $\sigma\le1/3+\epsilon$，令 $\epsilon\downarrow0$ 即得比 $2/5$ 更强的上界。[Eberhard–Green–Manners 原论文](https://annals.math.princeton.edu/2014/180-2/p05)

**c)** 给定 $n$ 个非零实数，取 $t$ 在 $[0,T]$ 均匀分布，只留下 $tx\bmod1$ 在 $(1/3,2/3)$ 的点。该圆周区间与自身之和不相交，故得到无和子集。每个固定非零 $x$ 被保留的概率随 $T\to\infty$ 趋 $1/3$，故最大的无和子集至少有 $n/3$ 个点。最后有零的集合至多损失一项，得 $\sigma\ge1/3$。

---
