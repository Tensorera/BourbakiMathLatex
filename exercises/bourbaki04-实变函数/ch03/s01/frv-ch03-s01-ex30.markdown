## 题面

a) 若 $m$ 与 $n$ 是满足 $0 < m < n$ 的两个整数，试证

$$
\int_ {0} ^ {+ \infty} \frac {x ^ {m - 1}}{1 + x ^ {n}} d x = \frac {\pi}{n \sin \frac {m \pi}{n}}.
$$

b) 试证：当 $0 < a < 1$ 时，积分 $\int_0^{+\infty} \frac{x^{a-1}}{1 + x} dx$ 对在紧区间中变动的 $a$ 一致收敛，并由 $a$ ) 推出

$$
\int_ {0} ^ {+ \infty} \frac {x ^ {a - 1}}{1 + x} d x = \frac {\pi}{\sin a \pi}.
$$

## 解答

a) 将 $z^{m-1}/(1+z^n)$ 沿 $0\le\arg z\le 2\pi/n$ 的环形扇区边界积分，内外半径分别趋于零和无穷。圆弧积分分别为 $O(r^m)$、$O(R^{m-n})$，都趋于零。两条射线的积分之和为 $(1-e^{2\pi i m/n})I$，其中 $I$ 为题中积分。扇区内只有简单极点 $\zeta=e^{i\pi/n}$，留数为 $\zeta^{m-n}/n=-e^{i m\pi/n}/n$。留数定理与 $1-e^{2i\theta}=-2i e^{i\theta}\sin\theta$ 给出 $I=\pi/(n\sin(m\pi/n))$。

b) 当 $a\in[A,B]\subset(0,1)$ 时，在 $(0,1)$ 上被积函数以 $x^{A-1}$ 为上界，在 $(1,\infty)$ 上以 $x^{B-2}$ 为上界。因此一致收敛，且积分连续依赖于 $a$。对有理数 $a=m/n$，代入 $x=u^n$ 后由 a) 得值 $\pi/\sin(\pi a)$。有理数稠密，且右侧连续，故同式对每个 $0<a<1$ 成立。

---
