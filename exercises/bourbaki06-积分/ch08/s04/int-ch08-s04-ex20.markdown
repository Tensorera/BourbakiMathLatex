## 题面

设 $G$ 为局部紧群，$\beta$ 为 $G$ 上的一个左 Haar 测度。

**a)** 设 $f$ 是 $G$ 上的一个有界数值函数，对左一致结构一致连续。证明对每个有界测度 $\mu$ （$G$ 上的），$\mu * f$ 都对左一致结构一致连续；此外，用 No. 7 的命题 19 的记号，$f$ （对 $G$ 中的一致收敛拓扑而言）是函数 $f_V * f$ 关于 $\mathfrak{B}$ 的截口滤子的极限。

**b)** 取 $\mathbf{G} = \mathbf{T}$ ；给出一个连续函数 $h$ （$\mathbf{T}$ 上的）的例子，它不是 $f*g$ 的形式，其中 $f$ 与 $g$ 属于 $\mathrm{L}^2 (\mathbf{T},\beta)$ 。（利用 Ch. IV, §6 的 Exers. 15 b) 与 16。）

## 解答

**a)** 左一致结构的差分是 $x$ 与 $xu$。因此
$$
\sup_x|(\mu*f)(xu)-(\mu*f)(x)|
\le \|\mu\|\sup_y|f(yu)-f(y)|,
$$
证明第一项。

第二项按原写法对非交换群不成立，左卷积的近似单位要求 $f$ 对右一致结构一致连续。取正仿射群 $G=\{(b,a):b\in\mathbb R,\ a>0\}$，乘法为 $(b,a)(d,c)=(b+ad,ac)$，取 $f(b,a)=\phi(b/a)$，其中 $\phi\in C_c(\mathbb R)$、$\phi(0)=1$。右乘 $(d,c)$ 把 $b/a$ 变为 $(b/a+d)/c$，故由 $\phi$ 的紧支承得 $\sup_x|f(x(d,c))-f(x)|\to0$，即 $f$ 左一致连续。对任一非负 Haar 可积的近似单位密度 $f_V$，
$$
(f_V*f)(0,a)=\int f_V(b,c)\phi(-b/a)\,d\beta(b,c)\longrightarrow0\quad(a\downarrow0),
$$
因为 $\{b=0\}$ 是 Haar 零集，且可用支配收敛。可是 $f(0,a)=1$，所以一致距离至少为一。若改用有界右一致连续的 $f$，则 $\sup_x|f(s^{-1}x)-f(x)|\to0$，按近似单位密度平均，此一致收敛便成立。原左一致连续假设则适用于右卷积近似单位（对右边的概率测度取平均）。

**b)** 以 $x$ 表示圆周坐标，取
$$
h(x)=\sum_{n\ge2}\frac{\sin(nx)}{n\log n}.
$$
此级数一致收敛。确实由对称性只需考虑 $0\le x\le\pi$。对从 $N$ 开始的尾和，当 $nx\le1$ 时每项绝对值至多 $x/\log N$，这些项之和至多 $1/\log N$。对余下的项，从 $M=\max(N,\lfloor1/x\rfloor+1)$ 开始，对几何和分部求和给尾和界 $C/(Mx\log M)\le C/\log N$。$x=0$ 时各项为零。因此 $h$ 连续，其 Fourier 系数的绝对值之和发散。若 $h=f*g$、$f,g\in L^2(\mathbb T)$，则 $\widehat h(n)=\widehat f(n)\widehat g(n)$，按 Plancherel 及 Cauchy–Schwarz 应绝对可和，矛盾。

---
