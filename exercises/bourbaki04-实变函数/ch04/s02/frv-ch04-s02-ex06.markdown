## 题面

设 $f(X)$ 是一个 n 次复系数多项式，并设

$$
\frac {1}{f (\mathrm{X})} = \sum_ {j = 1} ^ {q} \sum_ {h = 1} ^ {n _ {j}} \frac {\lambda_ {j h}}{(\mathrm{X} - r _ {j}) ^ {h}}
$$

是有理分式 $1 / f(\mathrm{X})$ 的部分分式分解 (Alg., VII. 7, n° 2)。证明：对任意规则函数 $b$ ，函数

$$
t \mapsto \sum_ {j = 1} ^ {q} \sum_ {h = 1} ^ {n _ {j}} \lambda_ {j h} \int_ {t _ {0}} ^ {t} \frac {(t - s) ^ {h - 1}}{(h - 1) !} e ^ {r _ {j} (t - s)} b (s) d s
$$

是方程 $f(\mathrm{D})x = b(t)$ 的一个积分。

## 解答

记题中所有卷积核的线性组合为
$$
K(s)=\sum_{j,h}\lambda_{jh}\frac{s^{h-1}}{(h-1)!}e^{r_js}.
$$
每项满足 $(D-r_j)^h K_{jh}=0$，故 $f(D)K=0$。展开 $1/f(X)$ 在无穷远的 Laurent 级数。项 $(X-r)^{-h}$ 中 $X^{-(m+1)}$ 的系数，恰是 $(s^{h-1}e^{rs}/(h-1)!)^{(m)}$ 在 $s=0$ 的值（两者均为 $\binom m{h-1}r^{m+1-h}$，$m<h-1$ 时为零）。设 $a_n$ 是 $f$ 的首项系数，则
$$
K^{(m)}(0)=0\ (m<n-1),\qquad K^{(n-1)}(0)=1/a_n.
$$
令 $u(t)=\int_{t_0}^tK(t-s)b(s)\,ds$。前 $n-1$ 次求导无边界项，第 $n$ 次产生 $b(t)/a_n$，对规则 $b$ 在其连续点成立。于是 $f(D)u=b+\int_{t_0}^t(f(D)K)(t-s)b(s)\,ds=b$，即为所求积分。

---
