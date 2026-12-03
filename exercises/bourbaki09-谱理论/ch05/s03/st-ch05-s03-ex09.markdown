## 题面

本习题的目标是给出 V, p. 455 定理 5 的另一个证明。设 G 为局部紧交换拓扑群，带有哈尔测度 $\mu$ 。我们用 $\widehat{f}$ 表示 $f \in \mathrm{L}^1(\mathrm{G})$ 的傅里叶变换，并用 $\mathcal{F}(\mathrm{G}) \subset \mathcal{C}_0(\widehat{\mathrm{G}})$ 表示 $\mathrm{L}^1(\mathrm{G})$ 上傅里叶变换的像。

**a)** 空间 $\mathcal{F}(\mathrm{G})$ 是 $\mathcal{C}_0(\mathrm{G})$ 的稠密子空间。

**b)** 对每个 $f \in \mathrm{L}^{1}(\mathrm{G})$ ，f 在巴拿赫代数 $\mathrm{L}^{1}(\mathrm{G})$ 中的谱半径等于 $\|\widehat{f}\|_{\infty}$ 。

**c)** 设 $\varphi\in\mathrm{Pos}(\mathrm{G})$ 。它是 $\mathrm{G}$ 上一致连续且有界的函数；对每个 $f\in\mathrm{L}^{1}(\mathrm{G})$ ，我们有

$$
\int_ {G} \int_ {G} f (x) \overline {{f (y)}} \varphi (x - y) d (\mu \otimes \mu) (x, y) \geqslant 0.
$$

**d)** 设 $\lambda$ 为 $\mathrm{L}^{1}(\mathrm{G})$ 上由 $\varphi$ 确定的连续线性型，并令 $b(f,g)=\lambda(f^{*}*g)$ （对所有 $(f,g)\in\mathrm{L}^{1}(\mathrm{G})\times\mathrm{L}^{1}(\mathrm{G})$ ）。映射 $b$ 是 $\mathrm{L}^{1}(\mathrm{G})$ 上的一个正埃尔米特型。

**e)** 对每个 $f \in \mathrm{L}^1(\mathrm{G})$ ，我们有 $|\lambda(f)|^2 \leqslant b(f, f)$ 。

**f)** 设 $f \in \mathrm{L}^{1}(\mathrm{G})$ ，$g = f^{*} * f \in \mathcal{C}_{b}(\mathrm{G})$ 。定义 $g_{1} = g$ 与 $g_{n+1} = g_{n} * g$ （对每个整数 $n \geqslant 1$ ）。对每个整数 $n \geqslant 1$ ，我们有 $|\lambda(f)| \leqslant \|g_{n}\|_{1}^{2^{-n}}$ 。

**g)** 对每个 $f \in \mathrm{L}^{1}(\mathrm{G})$ ，我们有 $|\lambda(f)| \leqslant \| \widehat{f} \|_{\infty}$ 。存在连续线性映射 $\widehat{\lambda}$ （定义在 $\mathcal{F}(\mathrm{G})$ 上），使得 $\lambda(f) = \widehat{\lambda}(\widehat{f})$ 对所有 $f \in \mathrm{L}^{1}(\mathrm{G})$ 成立。

**h)** 存在有界测度 $\nu$ （在 $\widehat{G}$ 上），使得 $\lambda(f) = \nu(\widehat{f})$ 对每个 $f \in \mathrm{L}^{1}(\mathrm{G})$ 成立；测度 $\nu$ 是正的，并且有

$$
\varphi (x) = \int_ {\widehat {\mathrm{G}}} \langle \chi , x \rangle d \nu (\chi)
$$

对所有 $x \in G$ 成立。

## 解答

**(a)** Fourier 变换把卷积变乘法、把对合变复共轭，且由 Riemann–Lebesgue 定理取值在 $C_0(\widehat G)$。其像分离不同特征标且在每点不全为零：若两个特征标对所有 $L^1$ 函数的积分相同，则它们几乎处处相等，由连续性与 Haar 测度全支撑便处处相等。对单个特征标同理可找到积分非零的测试函数。故由 Stone–Weierstrass 定理得稠密性。

**(b)** 对 $L^1(G)$ 的非零乘法泛函 $m$，选 $f_0$ 使 $m(f_0)\ne0$，置 $\chi(x)=m(\tau_x f_0)/m(f_0)$，其中 $\tau_x$ 为左平移。因 $(\tau_x f)*g=f*(\tau_xg)$，有 $m(\tau_x f)=\chi(x)m(f)$ 对所有 $f$。所以 $\chi$ 是连续群同态，且有界（平移保持 $L^1$ 范数）；同样考虑逆，得 $|\chi|=1$。再用 $f*f_0=\int f(x)\tau_x f_0\,d\mu(x)$，得 $m(f)=\int f(x)\chi(x)\,d\mu(x)$。故群特征标给出恰好全部非零乘法泛函，交换 Banach 代数的谱半径公式遂得结论（非幺情形额外的谱点 $0$ 不改半径）。

**(c)、(d)** 取 $\varphi(g)=\langle v,\pi(g)v\rangle$ 的循环实现。由酉性及 $h\to1$ 时 $\pi(h)v\to v$，
$$
|\varphi(gh)-\varphi(g)|\le\|v\|\,\|\pi(h)v-v\|
$$
给有界一致连续。题列二重积分等于 $\|\int f(x)\pi(x)v\,d\mu(x)\|^2$，故非负。若 $\lambda(f)=\int f\varphi$，则
$$
b(f,g)=\langle\pi(f)v,\pi(g)v\rangle,
$$
由卷积表示及对合得出，因而是正埃尔米特型。

**(e)、(f)** 题给常数暗含 $\varphi(1)=1$。一般令 $c=\varphi(1)=\|v\|^2$，则 Cauchy–Schwarz 给 $|\lambda(f)|^2\le c\,b(f,f)$；选择 $\varphi\equiv2$ 及积分为一的非负 $f$ 可反驳无因子的式。$c=0$ 时 $\varphi=0$，否则可先除以 $c$ 归一化。

在归一化情形，置 $T=\pi(f^**f)=\pi(f)^*\pi(f)\ge0$。由谱定理及 Jensen 不等式，
$$
|\lambda(f)|^{2n}\le\langle v,Tv\rangle^n
\le\langle v,T^nv\rangle
=\lambda(g^{*n})\le\|g^{*n}\|_1.
$$
所以按题定 $g_n=g^{*n}$，正确指数为 $1/(2n)$。指数 $2^{-n}$ 可用于每次将前项平方的序列 $g^{*2^{n-1}}$，却不适用于题定序列，例如在平凡群上取实数 $f>1$ 和 $n\ge3$。这里也无需 $g\in C_b$，这个附带断言对任意 $L^1$ 函数不成立。例如在 $\mathbb R$ 取 $f(x)=|x|^{-a}1_{(-1,1)}(x)$、$1/2<a<1$，$f^**f$ 在 $0$ 附近本质无界。

**(g)** 令 $n\to\infty$，由 (b) 与卷积的 Fourier 变换，得 $|\lambda(f)|\le c\,r(g)^{1/2}=c\|\widehat f\|_\infty$。所以 $\widehat\lambda(\widehat f)=\lambda(f)$ 良定义且有界，$c=1$ 正是题列界。

**(h)** 用 (a) 延拓 $\widehat\lambda$ 到 $C_0(\widehat G)$，再由 Riesz 表示得到有限测度 $\nu$。因
$\widehat\lambda(|\widehat f|^2)=\lambda(f^**f)\ge0$，用 (a) 一致逼近任一非负 $C_0$ 函数的平方根，可见 $\nu$ 正。按配对的正号 Fourier 约定，用 Fubini 有 $\lambda(f)=\int f(x)\int\langle\chi,x\rangle\,d\nu(\chi)\,d\mu(x)$。与原定义比较，两连续函数几乎处处相等，故处处相等。这就是所求表示。

---
