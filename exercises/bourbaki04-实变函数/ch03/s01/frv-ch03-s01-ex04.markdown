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

---
