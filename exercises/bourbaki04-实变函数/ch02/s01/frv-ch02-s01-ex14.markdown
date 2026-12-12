## 题面

设 $\mathbf{f}$ 是一个向量函数，它是某个规则函数 $\mathbf{f}'$（在 $[a, b]$ 上）的原函数，且满足 $\mathbf{f}(a) = \mathbf{f}(b) = 0$。证明：若 $\mathbf{M}$ 是 $\| \mathbf{f}'(x)\|$ 在 $[a, b]$ 中使 $\mathbf{f}'$ 连续的点所成之集上的上确界，则

$$
\left\| \int_ {a} ^ {b} \mathbf {f} (t) d t \right\| \leqslant \mathrm{M} \frac {(b - a) ^ {2}}{4}.
$$

## 解答

\(f'\) 规则，故连续点的余集至多可数。利用规则函数积分的带点黎曼和表述，在任一非退化小区间可选择 \(f'\) 的连续点作取样点，每项范数至多为 \(M\) 乘区间长。因此
\[
\left\|\int_s^t f'(x)\,dx\right\|\le M(t-s)\qquad(a\le s\le t\le b).
\]
由原函数的两端值为零，\(\|f(t)\|\le M\min(t-a,b-t)\)。对三角形函数积分，得到
\[
\Big\|\int_a^b f(t)\,dt\Big\|\le M\int_a^b\min(t-a,b-t)\,dt=M(b-a)^2/4.
\]

---
