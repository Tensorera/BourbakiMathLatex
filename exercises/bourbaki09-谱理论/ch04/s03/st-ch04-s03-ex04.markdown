## 题面

我们用 $\mu$ 表示 $\mathbf{R}$ 上的勒贝格测度。

**a)** 设 $\nu$ 是 $\mathbf{R}$ 上的测度，$a \in \mathbf{R}$ 且 $\nu(\{a\}) = 0$ 。对 $x \in \mathbf{R}$ 我们令

$$
f (x) = \left\{ \begin{array}{l l} \nu ([ a, x ]) & \text { if } x \geqslant a, \\ \nu ([ x, a ]) & \text { if } x \leqslant a. \end{array} \right.
$$

函数 f 是连续的，并且与之相伴的广义函数满足 $f' = \nu$ 。

**b)** 设 f 是 R 上的广义函数，使得 $f'$ 是一个测度 $\nu$ 。广义函数 f 与 R 上按上一问题方式定义的连续函数相伴。

**c)** 设 $f$ 是 $\mathbf{R}$ 上的广义函数，使得 $f^{(k)}$ 对每个整数 $k \geqslant 0$ 都是测度。那么 $f$ 是与 $\mathcal{C}^{\infty}(\mathbf{R})$ 中的函数相伴的广义函数。

## 解答

**(a)** 原题在 $x<a$ 的一支少了负号，并且一个单点 $a$ 无原子并不能保证连续。比如对 Lebesgue 测度取 $a=0$，题给函数是 $|x|$，导数不是 Lebesgue 测度；对 $\nu=\delta_b,\ b>a$，函数在 $b$ 处跳跃。

正确的右连续原函数是
$$
F(x)=
\begin{cases}
\nu((a,x]),&x\ge a,\\
-\nu((x,a]),&x<a.
\end{cases}
$$
它局部有界变差，在每个点的跳跃等于该点的原子质量。对测试函数 $\phi$，在 $x\ge a$ 的半轴交换两个积分，得到
$-\int_a^\infty F(x)\phi'(x)\,dx=\int_{(a,\infty)}\phi(t)\,d\nu(t)$；在另一半轴同样得到 $\int_{(-\infty,a)}\phi(t)\,d\nu(t)$，因为 $\nu(\{a\})=0$。Fubini 可限制在包含 $a$ 与测试函数支撑的有界区间。故 $F'=\nu$，且 $\nu$ 无原子时 $F$ 连续。

**(b)** 取上面的 $F$，则 $(f-F)'=0$，由第 3 题有 $f=F+c$ 作为分布。因此一般得到局部有界变差的代表，且加法常数任意。若 $\nu$ 无原子，才可断言这个代表连续。取 $f$ 为 Heaviside 函数即见原题的连续性断言不能照字面成立。

**(c)** 对每个 $k$，由 $f^{(k+1)}$ 是测度及 (b)，$f^{(k)}$ 有局部可积的代表。由于 $f^{(k)}$ 本身也是测度，这说明该测度对 Lebesgue 测度绝对连续，特别无原子。再对每个 $k$ 用 (b)，得到 $f^{(k)}$ 的连续代表 $F_k$。分布等式 $F_k'=F_{k+1}$ 表明 $F_k(x)-\int_0^x F_{k+1}(t)\,dt$ 为常数，故 $F_k$ 经典可微且导数是 $F_{k+1}$。递推得到 $F_0\in C^\infty(\mathbb R)$。

---
