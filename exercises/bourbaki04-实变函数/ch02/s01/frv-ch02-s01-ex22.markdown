## 题面

设 f 是连续递增的实函数，且 $\geqslant 0$（在区间 [0, 1] 上）。

a) 证明：存在一个凸函数 $g \geqslant 0$（在 [0,1] 上），使得 $g \leqslant f$ 且 $\int_0^1 g(t)dt \geqslant \frac{1}{2}\int_0^1 f(t)dt$（参见 I, p.~48, 习题 23）。

b) 证明：存在一个凸函数 $h$（在 [0, 1] 上），使得 $h \geqslant f$，并且

$$
\int_ {0} ^ {1} h (t) d t \leqslant 2 \int_ {0} ^ {1} f (t) d t.
$$

（对每个 $a$（满足 $0 < a \leqslant 1$），令 $f_a$ 是等于 $f$（当 $0 \leqslant t \leqslant a$）而等于 $f(a)$（当 $a \leqslant t \leqslant 1$）的函数；设 A 是使下列事实成立的 $a \in [0,1]$ 所成的集：存在凸函数 $h_a$（在 $[0,1]$ 上），满足 $h_a \geqslant f_a$ 且 $\int_0^1 h_a(t)dt \leqslant 2\int_0^1 f_a(t)dt$。证明上确界 $b$（A 的）仍属于 A，利用 I, p.~45 的习题 1。然后用反证法证明 $f_{b} = f$。为此，归结为证明下列结果：若 $\varphi$ 在 $[0, 1]$ 上连续且递增、非常数、且满足 $\varphi(0) = 0$，则存在一点 $c \in ]0, 1[$，使得 $\varphi(c) > 0$，并且使得线性函数 $\psi$（满足 $\psi(c) = \varphi(c)$ 及

$$
\psi (2 c - 1) = 0
$$

满足关系式 $\psi(t) \geqslant \varphi(t)$（对 $\max(0, 2c - 1) \leqslant t \leqslant c$）。

## 解答

---
