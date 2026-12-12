## 题面

设 $\mu$ 是 $X = [0, 2\pi]$ 上的 Lebesgue 测度。由下列各式定义的函数序列 $f_n$：

$$
f _ {0} (x) = \frac {1}{\sqrt {2 \pi}}, \quad f _ {2 n - 1} (x) = \frac {1}{\sqrt {\pi}} \cos n x, \quad f _ {2 n} (x) = \frac {1}{\sqrt {\pi}} \sin n x \quad (n \geqslant 1)
$$

在空间 $\mathcal{L}_{\mathbf{C}}^{2}$ 中是标准正交且完全的序列（参见 GT, X, §4, 命题 8）。证明相应的 Lebesgue 函数 $\mathrm{H}_n(x)$ 与 $x$ 无关，且 $\mathrm{H}_n \sim 4 / \pi \log n$。

## 解答

三角函数的标准积分给出正交归一。连续周期函数可由三角多项式一致逼近（Stone–Weierstrass 定理），而连续周期函数在 $[0,2\pi]$ 上的 $L^2$ 空间稠密，例如可先逼近为具有区间内部紧支集的连续函数。因此该序列完全。

题中的两个关于 $H_n$ 的结论须作修正。偶数指标 $2m$ 的核为
$$
K_{2m}(x,y)=\frac{1}{2\pi}D_m(x-y),\qquad
D_m(t)=1+2\sum_{j=1}^m\cos jt=\frac{\sin((m+1/2)t)}{\sin(t/2)} .
$$
故 $H_{2m}$ 与 $x$ 无关。奇数指标并非如此，例如 $H_1(\pi/2)=1$，而
$$
H_1(0)=\frac{1}{2\pi}\int_0^{2\pi}|1+2\cos y|\,dy>1,
$$
因为 $1+2\cos y$ 在正测度集上为负。奇、偶相邻指标的核只相差一个正弦乘积项，故 $\sup_x|H_{2m-1}(x)-H_{2m}(x)|\le4/\pi$。

偶数指标的精确主项由偶对称性及 $1/\sin(t/2)=2/t+O(t)$（$0<t\le\pi$）给出，
$$
H_{2m}=\frac{2}{\pi}\int_0^\pi\frac{|\sin((m+1/2)t)|}{t}\,dt+O(1)
=\frac{4}{\pi^2}\log m+O(1).
$$
最后一步代换 $u=(m+1/2)t$，并在 $[1,R]$ 上写 $|\sin u|=2/\pi+\psi(u)$，其中周期零均值函数 $\psi$ 的原函数有界，故 $\int_1^R\psi(u)/u\,du$ 由分部积分一致有界。由奇、偶比较，全部指标上实际有 $H_n(x)=\frac{4}{\pi^2}\log n+O(1)$，误差关于 $x$ 一致。

---
