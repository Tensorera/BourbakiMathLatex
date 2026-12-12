## 题面

设 $u$ 是方程 $x' = \lambda + \frac{x^2}{1 + t^2}$ 的当 $t = 0$ 时等于 0 的积分，并设 $J$ 是以 0 为左端点、$u$ 在其上连续的最大区间。

a) 证明：若 $\lambda \leqslant \frac{1}{4}$ ，则 $J = [0, +\infty[$ （用 IV, p.~199 的 exerc. 4）。

b) 证明：若 $\lambda >\frac{1}{4}$ ，则 $J = [0,a[$ ，其中

$$
\sinh \frac {\pi}{2 \sqrt {\lambda}} <   a <   \sinh \frac {\pi}{\sqrt {4 \lambda - 1}}
$$

（令 $x = y\sqrt{1 + t^{2}}$ 并用 exerc. 11）。

## 解答

令 $t=\sinh s,\ x=y\cosh s$，则
$$
y'=y^2-y\tanh s+\lambda,\qquad y(0)=0.
$$
**a)** 若 $0\le\lambda\le1/4$，$0$ 是下解，$\frac12\tanh s$ 是上解，因为把后者代入，导数减去右端等于 $\frac14-\lambda+\frac14\operatorname{sech}^2s$。若 $\lambda<0$，$0$ 是上解，任取 $B>\sqrt{-\lambda}$，常值 $-B$ 是下解。两种情形解均有界，故可在所有 $s\ge0$ 延拓。

**b)** 设 $\mu=\lambda-1/4>0$，$S=\operatorname{arsinh}a$。有 $y\ge0$ 且 $y'<y^2+\lambda$ 对 $s>0$、$y>0$ 成立，比较角变量 $\arctan(y/\sqrt\lambda)$ 给出 $S>\pi/(2\sqrt\lambda)$。为了判定题面所给的另一边，令 $z=y-\frac12\tanh s$，则
$$
z'=z^2+\mu-\tfrac14\operatorname{sech}^2s,\qquad
\frac{d}{ds}\arctan(z/\sqrt\mu)=\sqrt\mu-\frac{\sqrt\mu\,\operatorname{sech}^2s}{4(\mu+z^2)}.
$$
正的扣减项在任一初始非平凡紧区间上的积分严格为正。故达到 $z=+\infty$ 的时间严格大于 $\pi/(2\sqrt\mu)$，题面的上界方向有误。爆破解确实有限：$y'\ge(y-\tfrac12)^2+\mu>0$，积分得
$$
\frac{\pi}{2\sqrt\mu}<S\le
\frac{\pi/2+\arctan(1/(2\sqrt\mu))}{\sqrt\mu}<\frac{\pi}{\sqrt\mu}.
$$
$y$ 有界时可延拓，所以有限的 $S$ 对应 $y\to+\infty$；取双曲正弦便得到 $a$ 的界。

---
