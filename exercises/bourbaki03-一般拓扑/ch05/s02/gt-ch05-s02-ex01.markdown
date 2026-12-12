## 题面

设 E 是具有最小元素 $\omega$ 的全序集，并设 I 是 E 的一个区间，它包含 $\omega$ ，并以 $\omega$ 为其左端点。假设 E 与 I 满足公理 $(\mathrm{GR}_{\mathrm{I}}), (\mathrm{GR}_{\mathrm{II}}), (\mathrm{GR}_{\mathrm{IV}})$ 以及下面的公理：

$(\mathrm{GR}_{\mathrm{III}b})$ I 中由元素 $x > \omega$ 组成的集非空，且若 $x$ 是 I 中任一 $> \omega$ 的元素，则存在 I 中的 $y > \omega$ 使得 $y^2 \leqslant x$ 。

证明：存在递增映射 $f$ （$I$ 到 $\mathbf{R}$ 中的），使得 $f(\omega) = 0$ ，并且 $f(xy) = f(x) + f(y)$ ，只要 $x, y$ 与 $xy$ 都属于 $I$ ；并且 $f(I) \cap [0, f(b)]$ 在 $[0, f(b)]$ 中稠密，对一切 $b \in I$ 。

## 解答

可取非零的量度。固定 $a>\omega$，选 $t_0\in(\omega,a]$，再以 $(\mathrm{GR}_{\mathrm{III}b})$ 取 $t_{n+1}>\omega$ 使 $t_{n+1}^2\le t_n$。对 $t>\omega$ 令 $N_t(x)$ 为 $t^j$ 已定义且 $t^j\le x$ 的最大 $j\ge0$，它由阿基米德公理存在。这里可按正文的约定取幂：前面的幂须在 $I$ 内，最后一个乘积可落在 $E$；若最后一项仍在 $I$，结合律可重新分组。

用序在两侧都保严格不等号及幂的重新分组，可得
$$
N_t(x)+N_t(y)\le N_t(xy)\le N_t(x)+N_t(y)+1
$$
（$xy\in I$）。事实上设 $p=N_t(x),q=N_t(y)$，两低次幂之积 $\le xy$；若 $t^{p+q+2}$ 也 $\le xy$，两个较高幂 $t^{p+1}>x,t^{q+1}>y$ 都在 $I$，相乘严格大于 $xy$，矛盾。类似地，若 $k=N_s(t)\ge1,m=N_t(x)$，则
$$
km\le N_s(x)<(k+1)(m+1).
$$
左侧来自 $(s^k)^m\le t^m\le x$；若右侧不成立，$(s^{k+1})^{m+1}\le x$，由 $s^{k+1}>t$ 将得到 $t^{m+1}\le x$，矛盾。比较中如较高幂已超出 $I$，它本来就不能 $\le x$；所有使用的低次幂仍可按正文分组。

$N_{t_n}(a)\ge2^n$。对每个 $x>\omega$ 也有 $N_{t_n}(x)\to\infty$：否则它被某 $m$ 在无穷多个 $n$ 上控制，而取 $p$ 使 $x^p>t_0$，对 $N_{t_n}(t_0)\ge2^n$ 足够大的这些 $n$，会有 $(t_n^{m+1})^p\le t_0$，与 $t_n^{m+1}>x$ 矛盾。设 $R_n=N_{t_n}(x)/N_{t_n}(a)$，对充分大的 $n$ 为正。当 $j\ge n$，用 $k=N_{t_j}(t_n)\ge2^{j-n}$ 的上式分别估计分子与分母，得到
$$
\frac{k}{k+1}\frac{N_{t_n}(a)}{N_{t_n}(a)+1}
\ \le\ \frac{R_j}{R_n}\ \le\
\frac{k+1}{k}\frac{N_{t_n}(x)+1}{N_{t_n}(x)}.
$$
给定误差，先取 $n$ 使两计数大，再令 $j-n$ 足够大；迟后的所有比值 $R_j$ 两两相对接近。因此 $\log R_j$ 为 Cauchy 数列，$R_j$ 收敛到正数。令其极限为 $f(x)$，取 $f(\omega)=0$。计数保序，故 $f$ 递增；把第一组不等式除以 $N_{t_n}(a)$ 取极限即得加法性，且 $f(a)=1$。

最后 $f(t_n)\le1/N_{t_n}(a)\to0$，因为 $N_{t_n}(a)f(t_n)\le f(a)$。对 $m=N_{t_n}(b)$，用第二组计数不等式以 $s=t_j$，除以 $N_{t_j}(a)$，令 $j\to\infty$ 得 $f(b)\le(m+1)f(t_n)$。故 $[0,f(b)]$ 每一点距离诸 $f(t_n^k)=k f(t_n)$（$0\le k\le m$）中的一个至多 $f(t_n)$，从而得稠密。

---
