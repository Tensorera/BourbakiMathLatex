## 题面

我们沿用前一习题的假设，即 u 是线性、紧的，且假设条件 (i) 至 (v) 成立。自同态 $^{t}u$ 也是紧的。

**a)** 设 $\eta \in \mathrm{C}^{\circ} - \{0\}$ 。对每个 $\lambda \in \mathbf{R}_{+}$ （满足 $\lambda < \lambda_{\mathrm{m}}$ ），唯一解 $\xi(\lambda)$ （方程 $\xi - \lambda^{t}u(\xi) = \eta$ 的）属于 $\mathrm{C}^{\circ}$ 。（若 $x \in \mathrm{C}$ ，设 $y \in \mathrm{C}$ 满足 $y - \lambda u(y) = x$ ；则 $\langle y, \eta \rangle = \langle x, \xi \rangle$ 。）

**b)** 设 $x_{0} \in \mathring{C}$ 。映射 $\lambda \mapsto \langle x_{0}, \xi(\lambda) \rangle$ 当 $\lambda$ 趋于 $\lambda_{m}$ 时趋于无穷。证明值 $\xi(\lambda)/\langle x_{0}, \xi(\lambda) \rangle$ 所成的集有一个聚点 $\xi_{m}$ 满足：

**(i)** $\xi_{\mathrm{m}}\in \mathrm{C}^{\circ}$ ;

**(ii)** $\langle x_{0},\xi_{m}\rangle=1;$

**(iii)** $\xi_{\mathrm{m}} = \lambda_{\mathrm{m}}^{t}u(\xi_{\mathrm{m}})$ .

**c)** 设 $f \in E$ 满足 $\langle f, \xi_{m} \rangle = 0$ 。对 $\lambda \in R_{+}$ （满足 $\lambda < \lambda_{m}$ ），用 $x(\lambda)$ 表示唯一解 $x$ （方程 $x - \lambda u(x) = f$ 在 E 中的）。证明 $x(\lambda)$ 所成的集在 E 中有界（设 d 是定义 E 的拓扑的距离；若存在序列 $\lambda_{n} \to \lambda_{m}$ 使 $x(\lambda_{n})$ 趋于无穷，置 $\hat{x}_{n} = x(\lambda_{n}) / d(0, x(\lambda_{n}))$ ，并证明序列 $(\hat{x}_{n})$ 收敛于一个元素 $\hat{x}$ ，它满足 $d(0, \hat{x}) = 1$ 、$\hat{x} = \lambda u(\hat{x})$ 与 $\langle \hat{x}, \xi_{m} \rangle = 0$ ，这与必有 $\hat{x} \in \mathring{C}$ 的事实矛盾）。

**d)** 存在唯一的元素 $x \in E$ 满足 $f = x - \lambda_{\mathrm{m}} u(x)$ 与 $\langle x, \xi_{\mathrm{m}} \rangle = 0$ 。（关于存在性，利用前一问题证明存在一个序列 $(\lambda_{n})$ 收敛于 $\lambda_{m}$ ，使 $(x(\lambda_{n}))$ 收敛于一个满足所需条件的元素 x。）

**e)** 自同态 $1_{\mathrm{E}'} - \lambda_{\mathrm{m}}{}^{t}u$ （$\mathrm{E}'$ 的）通过过渡到子空间诱导极集 $x_{\mathrm{m}}^{\circ}$ （$x_{\mathrm{m}}$ 的）上的一个双射。

**f)** 特征空间 $\operatorname{Ker}(1_{\mathrm{E}} - \lambda_{\mathrm{m}}u)$ 的维数为 1，且等于 $1_{E} - \lambda_{m}u$ 的像的极集。

第四章

## 解答

使用习题 27 在紧线性 Fréchet 情形的校正构造取得 $x_m$，并用习题 29 的线性结论。

a) 令 $L_\lambda=1-\lambda u$。对内点 $x$，$L_\lambda^{-1}x$ 正，由习题 29 b)。对 $x\in C$，加一个趋零的正内点再用 $L_\lambda^{-1}$ 连续且锥闭，得 $L_\lambda^{-1}x\in C$。于是 $\xi(\lambda)$ 即转置逆施于 $\eta$，对 $x$ 的值为 $\eta(L_\lambda^{-1}x)\ge0$。

b) 由特征方程，$\xi(\lambda)(x_m)=\eta(x_m)/(1-\lambda/\lambda_m)\to\infty$，且 $\eta(x_m)>0$。$x_m\le Mx_0$ 对某 $M>0$，故 $\xi(\lambda)(x_0)\to\infty$。归一化的正泛函全在 $x_0$ 取值一，构成等度连续族：取对称零邻域 $V$ 使 $x_0\pm V\subset C$，则各归一化泛函在 $V$ 上绝对值至多一。由极集的弱星紧性，取沿 $\lambda\uparrow\lambda_m$ 的聚点 $\xi_m$。对每个测试向量在方程中取极限，右端 $\eta/\xi(\lambda)(x_0)$ 趋零，给所列范数化和特征方程。

c) 写 $H=\ker\xi_m$。对每个 $\lambda<\lambda_m$，在原方程用 $\xi_m$ 求值，得 $(1-\lambda/\lambda_m)\xi_m(x(\lambda))=0$，所以 $x(\lambda)\in H$。选连续半范数 $p$ 使 $u$ 的 $p$-单位球像相对紧。若解族的 $p$ 值有界，则方程直接给整族相对紧且有界。否则取参数子列 $\lambda_n\to\lambda_*\in[0,\lambda_m]$ 且 $p(x(\lambda_n))\to\infty$。除以这一半范数并用紧性，得子列归一化极限 $z$ 满足 $p(z)=1$、$z=\lambda_*uz$、$\xi_m(z)=0$。若 $\lambda_*<\lambda_m$，与可逆性矛盾；若等于 $\lambda_m$，由习题 29 c)，$z$ 为 $x_m$ 的非零倍数，而 $\xi_m(x_m)>0$（内点给严格正值），仍矛盾。因此有界。无需假定一个任意的相容距离有齐次性。

d) $\lambda_n\uparrow\lambda_m$ 时，解族有界，紧性及 $x(\lambda_n)=\lambda_n u(x(\lambda_n))+f$ 给一个收敛子列。极限在 $H$ 且解临界方程。两个解之差属于 $\mathbb R x_m\cap H=0$，故唯一。

e) $E=\mathbb R x_m\oplus H$，且 $L_{\lambda_m}$ 在 $H$ 上由 d) 为连续双射，Fréchet 开映射定理给连续逆。因此转置在 $x_m$ 的零化子上是同构。

f) 由习题 29 c)，左侧核为 $\mathbb R x_m$，确为一维。原算子像的极集按对偶配对属于 $E'$，是转置算子的核 $\mathbb R\xi_m$。与 $\mathbb R x_m$ 相等的是转置算子像在 $E$ 中的零化子，这由 e) 以及转置算子将 $\xi_m$ 送到零得到。原表述应区分这两个对偶空间。

---
