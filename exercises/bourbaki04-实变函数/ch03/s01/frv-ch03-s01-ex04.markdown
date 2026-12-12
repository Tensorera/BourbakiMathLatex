## 题面

由柯西–施瓦茨不等式推出：对每个函数 $u$ （它是 $[a, b]$ 上某个规则函数的原函数），以及每个连续函数 $h > 0$ （在 $[a, b]$ 上），有

$$
\left| u (b) ^ {2} - u (a) ^ {2} \right| \leqslant 2 \left(\int_ {a} ^ {b} u ^ {\prime 2} (t) h (t) d t\right) ^ {1 / 2} \left(\int_ {a} ^ {b} \frac {u ^ {2} (t)}{h (t)} d t\right) ^ {1 / 2}
$$

只要右端的两个积分收敛。

取 $a = 0$ ，$b = \pi / 2$ ，$h(t) = 1$ 以及

$$
u (t) = c _ {1} \cos t + c _ {2} \cos 3 t + \dots + c _ {n} \cos (2 n - 1) t,
$$

其中对每个 j 有 $c_{j} \geqslant 0$ ，由此推出卡尔森不等式

$$
\sum_ {j} c _ {j} \leqslant \sqrt {\pi} \left(\sum_ {j} c _ {j} ^ {2}\right) ^ {1 / 4} \left(\sum_ {j} \left(j - \frac {1}{2}\right) ^ {2} c _ {j} ^ {2}\right) ^ {1 / 4}.
$$

## 解答

设 $v$ 为题设的规则被积函数。$u(b)^2-u(a)^2=2\int_a^b u(t)v(t)\,dt$。这可由原函数的积分表达式，利用规则函数的阶梯函数一致逼近得到，也可直接用分部积分。将柯西–施瓦茨不等式用于 $v\sqrt h$ 和 $u/\sqrt h$ 即得第一式，其中 $v$ 在连续点等于 $u'$。

令 $m_j=2j-1$。在 $[0,\pi/2]$ 上，$\cos(m_jt)$ 彼此正交，$\sin(m_jt)$ 也彼此正交，二者的各项平方积分均为 $\pi/4$。这由积化和差及 $\sin(k\pi)=0$ 得出。题给 $u$ 满足 $u(\pi/2)=0$、$u(0)=\sum_jc_j$，于是
$$
\left(\sum_jc_j\right)^2\le
\frac{\pi}{2}\left(\sum_jc_j^2\right)^{1/2}
                 \left(\sum_j(2j-1)^2c_j^2\right)^{1/2}.
$$
将 $2j-1=2(j-1/2)$ 代入并开平方。

---
