## 题面

除另有说明外，在本节的各习题中，E 表示一个复希尔伯特空间。

**a)** 设 $D \subset C$ 是开单位圆盘。设 f 是 $\overline{D}$ 的一个邻域中的全纯函数的芽。对每个 $z \in D$ ，我们有

$$
f (z) = i \mathcal {I} (f (0)) + \frac {1}{2 \pi} \int_ {0} ^ {2 \pi} \mathcal {R} (f (e ^ {i \theta})) k (e ^ {i \theta}, z) d \theta
$$

其中 $k(z, w) = (z + w) / (z - w)$ 对 $(z, w) \in \mathrm{D} \times \mathrm{D}$ 。（注意

$$
k (e ^ {i \theta}, z) = 1 + 2 \sum_ {n = 1} ^ {+ \infty} z ^ {n} e ^ {- i n \theta}
$$

并使用 f 在 0 附近的泰勒展开。）

**b)** 设 $f$ 是 D 上的全纯函数，使得 $\mathcal{R}(f(z)) > 0$ 对所有 $z \in \mathrm{D}$ 成立。测度 $\mu_r = \frac{1}{2\pi} \mathcal{R}(f(re^{i\theta})) d\theta$ （$[0, 2\pi]$ 上的）当 $r \to 1$ 时淡收敛于一个有界正测度 $\nu$ ，并且我们有

$$
f (z) = i \mathcal {I} (f (0)) + \frac {1}{2 \pi} \int_ {0} ^ {2 \pi} \mathcal {R} (f (e ^ {i \theta})) k (e ^ {i \theta}, z) d \nu (\theta)
$$

对所有 $z \in D$ 成立。（化归到 $f(0) = 1$ 的情形，并注意这时诸测度 $\mu_{r}$ 是总质量为 1 的正测度。）

**c)** 设 H 是由这样的 $z \in C$ 组成的 C 的开子集：$\mathcal{I}(z) > 0$。设 $f: H \to C$ 是全纯函数。f 的像含于 H 当且仅当存在 R 上的有界正测度 $\nu$ 以及实数 $a \geqslant 0$ 使得

$$
f (z) = \mathcal {R} (f (i)) + a z + \int_ {\mathbf {R}} \frac {1 + x z}{x - z} d \nu (x)
$$

对所有 $z \in \mathbf{H}$ 成立。

**d)** 设 I 是 $\mathbf{R}$ 中的非空开区间，并设 $f\colon \mathrm{I}\to \mathbf{R}$ 。记 $\mathrm{J} = \mathbf{R} - \mathrm{I}$ 。下列条件等价（“勒夫纳定理”）：

**(i)** 函数 $f$ 属于 $\operatorname{Loe}(\mathbf{I})$ ；

**(ii)** 存在解析函数 $\widetilde{f}$ ，它定义在 $(\mathbf{C} - \mathbf{R}) \cup I$ 上、到 I 的限制与 $f$ 一致，并且满足 $\mathcal{I}(f(z)) > 0$ 若 $\mathcal{I}(z) > 0$ ；

**(iii)** 存在 J 上的有界测度 $\nu$ 以及偶 $(a,b)\in\mathbf{R}_{+}\times\mathbf{R}$ 使得

$$
f (x) = a x + b + \int_ {\mathrm{J}} \frac {1 + x y}{y - x} d \nu (y)
$$

对所有 $x \in I$ 成立。

（首先直接验证 (iii) 蕴含 (i) 与 (ii)；为证明 (i) 蕴含 (iii)，单独处理 I = R 的情形，并把其他情形化归为 I = R $_{+}^{*}$ 的情形，对此应用上一个习题；最后，为证明 (ii) 蕴含 (iii)，应用 c) 部分并验证由此给出的 R 上的测度 $\nu$ 的支撑含于 J。）

## 解答

a) 将 $k(e^{i\theta},z)=1+2\sum_{n\ge1}z^ne^{-in\theta}$ 代入。若 $f(z)=\sum a_nz^n$，则边界实部的第零 Fourier 系数为 $\operatorname{Re}a_0$，第 $n>0$ 系数为 $a_n/2$。积分还原 $f-i\operatorname{Im}f(0)$，得式。

b) 先将测度视为圆周上的测度。其实部平均恒为 $\operatorname{Re}f(0)$，故由弱星紧性有极限点。把 a) 用于 $f(rz)$ 并取极限，任何极限点 $\nu$ 满足
$$
f(z)=i\operatorname{Im}f(0)+\int_{\mathbb T}\frac{\zeta+z}{\zeta-z}\,d\nu(\zeta).
$$
此处原式的积分只应含核和 $d\nu$，无需额外边界实部或 $1/(2\pi)$。幂级数比较决定 $\nu$ 的所有非负阶 Fourier 系数，实测度的负阶由共轭决定，故唯一并且整族收敛。若以闭区间 $[0,2\pi]$ 表示圆周，则还可说明两个端点各分得 $\nu$ 在圆周点 1 处原子的半量：由上式，$\mu_r$ 是 $\nu$ 的 Poisson 卷积，来自该原子的 Poisson 核两侧对称，其余测度在这点无原子，趋于该点的邻域质量可任意小。

c) 令 $w=(z-i)/(z+i)$，对 $g(w)=-if(z)$ 用 b)。圆周点 $\zeta=1$ 的质量给 $az$，其余点写为 $\zeta=(x-i)/(x+i)$ 时，有
$$
i\frac{\zeta+w}{\zeta-w}=\frac{1+xz}{x-z}.
$$
取推前测度即得表示。反向，其虚部为 $a\operatorname{Im}z+\int(1+x^2)\operatorname{Im}z/|x-z|^2\,d\nu(x)$，所以非负，并且恰当 $a$ 与 $\nu$ 至少一项非零时严格为正。若允许两项都为零便出现实常数，因此题中的严格版本须加这一例外。

d) (iii) 应要求正测度，(ii) 要么允许虚部非负，要么把实常数单独列出。正表示在 $\mathbb C\setminus J$ 给全纯延拓；由 c) 的计算知虚部非负。对任意 $y\in J$，
$$
\frac{1+xy}{y-x}=(1+y^2)(y-x)^{-1}-y,
$$
在 $I$ 上算子单调，因为 $y-u,y-v$ 对给定 $y$ 均有同一个严格符号，求逆反转这一范围的次序。对核的原式积分在谱的紧集上一致有界，故保序积分给 (i)。反之由 (ii) 及 c)，对任意 $[c,d]\subset I$，$\int_c^d\operatorname{Im}\widetilde f(x+i\eta)\,dx\to0$。表示虚部的正积分及 Fatou 给出其下极限至少为 $\pi\int_{(c,d)}(1+y^2)d\nu(y)$，因为内层为 Poisson 核。故 $\nu((c,d))=0$，取覆盖可知 $\nu$ 支撑在 $J$，得到 (iii)。

最后证明 (i) 蕴含 (ii)。若 $I=\mathbb R$，习题 25 d) 给仿射公式。任一其他开区间都可由正半轴经一个保持上半平面的递增实 Möbius 映射得到。例如有限区间 $(a,b)$ 用 $t\mapsto (a+bt)/(1+t)$；半无限区间用平移或 $b-1/t$。这些映射算子单调，由求逆反序可见。于是只需正半轴。对该区间上的 $f$，令 $f_n(t)=f(1/n+nt/(n+t))$。它算子单调，且由习题 25 c) 局部 Lipschitz，所以 $h_n=f_n-f(1/n)$ 非负有界、零端为 $O(t)$。这些性质已足以应用习题 27 的证明，得 $h_n(t)=\int t/(t+s)\,d\nu_n(s)$。定义 $d\rho_n=s(1+s)^{-2}d\nu_n$，则
$$
f_n(z)-f_n(1)=\int_{[0,\infty]}\frac{(z-1)(1+s)}{z+s}\,d\rho_n(s),
\qquad
\rho_n([0,\infty])\le2(f_n(2)-f_n(1)).
$$
右端测度总质量一致有界，因为 $f_n(t)\to f(t)$ 对每个正 $t$ 成立。取在紧化区间 $[0,\infty]$ 上弱收敛的子列。核在两端有连续极限，在 $z\in\mathbb C\setminus(-\infty,0]$ 的紧集上一致有界，且对上半平面虚部非负。用极限测度及常数 $f(1)$ 得到所需的全纯 Pick 延拓，在正实轴上等于 $f$。复合反 Möbius 映射给一般区间；非恒定时由开映射定理，虚部在上半平面严格为正。

---
