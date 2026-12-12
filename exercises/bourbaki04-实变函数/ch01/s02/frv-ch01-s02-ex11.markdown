## 题面

设 $f$ 是复函数，在开区间 $I$ 上连续、处处不为零，并且在 $I$ 的每一点都具有右导数。为使 $|f|$ 在 $I$ 上递增，必须且只需 $\mathcal{R}(f_d' / f) \geqslant 0$ 在 $I$ 上成立。

## 解答

由于 $f(x)\ne0$，用乘法公式及正实平方根的链式法则得到
$$
(|f|)'_d(x)=\frac{\operatorname{Re}(\overline{f(x)}\, f'_d(x))}{|f(x)|}
=|f(x)|\,\operatorname{Re}\bigl(f'_d(x)/f(x)\bigr).
$$
故条件等价于 $|f|$ 的右导数处处非负。对连续实函数，本节单调性定理说明这与递增等价。

---
