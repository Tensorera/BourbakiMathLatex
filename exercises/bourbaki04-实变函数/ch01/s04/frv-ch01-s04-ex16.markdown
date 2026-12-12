## 题面

\* 设 $f$ 是 $]0, +\infty[$ 上的正凸函数，而 $a, b$ 是两个任意实数。证明在下列情形中函数 $x^a f(x^{-b})$ 在 $]0, +\infty[$ 上凸：

$$
1 ^ {\circ} a = \frac {1}{2} (b + 1), | b | \geqslant 1;
$$

$2^{\circ} x^{a} f(x^{-b})$ 递增，$a(b - a) \geqslant 0$，$a \geqslant \frac{1}{2}(b + 1)$；

$3^{\circ} x^{a} f(x^{-b})$ 递减，$a(b-a) \geqslant 0$，$a \leqslant \frac{1}{2}(b+1)$。

在对 $f$ 的同样假设下，证明 $e^{x / 2}f(e^{-x})$ 是凸的（利用 I, p.~45 的习题 2）。*

## 解答

先设 $f$ 光滑，记 $z=x^{-b}$、$F=x^a f(z)$。两次求导并整理得到
$$
F''(x)=\frac{2a-b-1}{x}F'(x)
+\frac{a(b-a)}{x^2}F(x)+b^2x^{a-2}z^2 f''(z).
$$
在 $1^\circ$ 中首项为零，且 $a(b-a)=(b^2-1)/4\ge0$；在 $2^\circ,3^\circ$ 中首项由 $F'$ 与 $2a-b-1$ 同号而非负，其余两项也非负。因而 $F$ 凸。

对一般 $f$，不能用任意平滑直接保留 $F$ 的单调性，可改用乘法尺度上的平滑。取非负、积分一、支撑趋于零的光滑核 $\rho_\varepsilon(s)$，令
$$
f_\varepsilon(t)=\int_{\mathbf R}\rho_\varepsilon(s)f(e^s t)\,ds.
$$
它在 $\log t$ 坐标中是通常卷积，故光滑，且为正凸函数并局部一致趋于 $f$。当 $b\ne0$，
$$
x^a f_\varepsilon(x^{-b})
=\int_{\mathbf R}\rho_\varepsilon(s)e^{as/b}F(e^{-s/b}x)\,ds,
$$
故原 $F$ 的单调方向被保留。应用光滑情形并取极限即可。$b=0$ 时所列条件若成立，必为 $a=0$ 的常函数个案。

对 $H(x)=e^{x/2}f(e^{-x})$，光滑时记 $z=e^{-x}$，直接算得 $H''(x)=e^{x/2}(f(z)/4+z^2 f''(z))\ge0$。用同一 $f_\varepsilon$ 逼近取极限，得一般情形的凸性。

---
