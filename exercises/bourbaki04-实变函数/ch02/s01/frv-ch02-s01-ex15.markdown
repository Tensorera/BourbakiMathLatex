## 题面

设 $\mathbf{f}$ 是连续实函数，在区间 $[0, a]$ 上严格递增，且满足 $f(0) = 0$；设 $g$ 是它的反函数，定义在 $[0, f(a)]$ 上且严格递增；证明

$$
x y \leqslant \int_ {0} ^ {x} f (t) d t + \int_ {0} ^ {y} g (u) d u
$$

对 $0 \leqslant x \leqslant a$ 与 $0 \leqslant y \leqslant f(a)$ 成立，且仅当 $y = f(x)$ 时取等号（把 $xy - \int_{0}^{x} f(t) dt$ 作为 x 的函数研究其变差（y 固定））。由此推出：对 $x \geqslant 0$，$y \geqslant 0$，p > 1，$p' = p/(p - 1)$，有 $xy \leqslant ax^{p} + by^{p'}$（对 a > 0，b > 0 且 $(pa)^{p'}(p'b)^{p} \geqslant 1$）。

## 解答

固定 \(y\)，函数 \(xy-\int_0^x f(t)\,dt\) 对 \(x\) 的导数是 \(y-f(x)\)，故在且仅在 \(x_*=g(y)\) 取最大值（端点情形相同）。在矩形 \([0,x_*]\times[0,y]\) 内按纵、横切片计算 \(\{(t,u): f(t)\le u\}\) 的面积，得
\[
x_*y-\int_0^{x_*}f(t)\,dt=\int_0^y g(u)\,du .
\]
这同时证明不等式和等号判据。

取 \(f(t)=pa\,t^{p-1}\)，在任意足够长的区间应用上式。其逆为 \(g(u)=(u/(pa))^{1/(p-1)}\)，所以
\[
xy\le ax^p+\frac{(pa)^{-1/(p-1)}}{p'}\,y^{p'}.
\]
题设的系数条件等价于 \(b\ge (pa)^{-1/(p-1)}/p'\)，即得结论。

---
