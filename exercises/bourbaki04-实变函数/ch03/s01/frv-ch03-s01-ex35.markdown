## 题面

通过对参数求导并利用习题 33 c) ，证明公式

$$
\begin{array}{l} \int_ {0} ^ {+ \infty} e ^ {- x ^ {2}} \cos \alpha x d x = \frac {\sqrt {\pi}}{2} e ^ {- \alpha^ {2}}, \quad \int_ {0} ^ {+ \infty} \frac {1 - e ^ {- \alpha x ^ {2}}}{x ^ {2}} d x = \sqrt {\pi \alpha} \\ \int_ {0} ^ {+ \infty} \exp \left(- x ^ {2} - \frac {\alpha^ {2}}{x ^ {2}}\right) d x = \frac {\sqrt {\pi}}{2} e ^ {- 2 \alpha} \quad (\alpha > 0). \end{array}
$$

## 解答

第一式的指数需为 $-\alpha^2/4$；若右端保留 $e^{-\alpha^2}$，则左端应写 $\cos(2\alpha x)$。设 $J(\alpha)=\int_0^\infty e^{-x^2}\cos(\alpha x)\,dx$。参数导数受 $xe^{-x^2}$ 控制，分部积分得
$$
J'(\alpha)=-\int_0^\infty xe^{-x^2}\sin(\alpha x)\,dx
=-\frac\alpha2 J(\alpha).
$$
第 33 题给出 $J(0)=\sqrt\pi/2$，所以 $J(\alpha)=(\sqrt\pi/2)e^{-\alpha^2/4}$。

第二式对 $\alpha\ge0$ 成立。写 $(1-e^{-\alpha x^2})/x^2=\int_0^\alpha e^{-s x^2}\,ds$。换序积分（被积函数非负），再由第 33 题及尺度变换得
$$
\int_0^\alpha \frac{\sqrt\pi}{2\sqrt s}\,ds=\sqrt{\pi\alpha}.
$$
这也对应于对 $\alpha>0$ 求参数导数后，再用零初值积分。

设第三个积分为 $K(\alpha)$。在 $\alpha$ 的正紧区间内，参数导数在零附近以常数倍 $x^{-2}e^{-\alpha_0^2/x^2}$ 控制，在无穷远有高斯衰减。因此可求导。代入 $u=\alpha/x$，得到
$$
K'(\alpha)=-2\alpha\int_0^\infty x^{-2}e^{-x^2-\alpha^2/x^2}\,dx=-2K(\alpha).
$$
当 $\alpha\downarrow0$，支配收敛给出 $K(0+)=\sqrt\pi/2$。解此方程即得第三式。

---
