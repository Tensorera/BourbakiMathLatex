## 题面

设 A 是一个交换环，E 是具有 n 个元素的基的 A-模，Φ 是 E 上的对称双线性型。设 e 是 $\bigwedge^{n}$ E 中组成该模的基的一个元素，$\Delta$ 是 $\Phi$ 关于 $e$ 的判别式，$\varphi_{p}$ 是 $\bigwedge^{p}$ E 到 $\bigwedge^{n-p}$ E\* 上的典范同构（关于 $e$）（第 III 章，§8，第 5 小节）。对 $x \in \bigwedge^{p}$ E，令 $d_{(p)}(x) = \bar{\varphi}_{n-p}^{-1}(d_{\Phi(p)}(x))$；证明映射 $d_{(p)}$ （$\bigwedge^{p}$ E 到 $\bigwedge^{n-p}$ E 中的）具有下列性质：

a) 对每个 $x \in \wedge \mathrm{E}$，有 $d_{(n - p)}(d_{(p)}(x)) = (-1)^{p(n - p)}\Delta x$。

b) 对每对元素 $x, y$ （属于 $\wedge$ E），有

$$
x \wedge d _ {(p)} (y) = \Phi_ {(p)} (x, y) e \quad \text { and } \quad \Phi_ {(n - p)} (d _ {(p)} (x), d _ {(p)} (y)) = \Delta \Phi_ {(p)} (x, y).
$$

c) 进一步假设 A 是一个体且 $\Phi$ 非退化。那么，若 $x$ 是对应于 E 的子空间 F 的一个可分解 $p$-向量 $\neq 0$（第 III 章，§ 7，第 3 小节），则 $d_{(p)}(x)$ 是一个可分解 $(n-p)$-向量 $\neq 0$，对应于与 F 正交的子空间 F $^{0}$。

d) 将前面的结果推广到如下情形：（A 为交换环，）$\Phi$ 是 $\varepsilon$-埃尔米特半双线性型（关于 A 的一个对合自同构 $J \neq 1$）。

## 解答

写 $w_p(x,z)$ 为 $x\wedge z$ 在所选顶次基 $e$ 上的系数。由外积的典范对偶，题中的 $d_{(p)}$ 是唯一满足
$$
w_p(x,d_{(p)}y)=\Phi_{(p)}(x,y)
$$
的映射。这已给出 b) 的第一个公式。

取一组基，先令其顶次外积为 $e$。记 $G$ 为 $\Phi$ 的 Gram 矩阵，$G_p$ 为其 $p$ 阶外幂矩阵。记 $C_p$ 为按基将线性泛函的坐标送到其补指标外积、附加相应置换符号的矩阵，即 $x\wedge C_p f=f(x)e$。于是 $C_{n-p}C_p=(-1)^{p(n-p)}I$，且有对任何方阵 $G$ 成立的恒等式
$$
G_{n-p}C_p G_p^{\mathsf T}=(\det G)C_p .
$$
为见此式，当 $G$ 可逆时，用 $G$ 作用于两个外积因子，使顶次外积乘 $\det G$，并用 $G_p^{-1}x$ 代入 $w_p$，便得
$x\wedge G_{n-p} C_pG_p^{\mathsf T}f=(\det G)f(x)e$。一般情形对整数上的通用矩阵在其分式域证明，然后按多项式恒等式专门化。这些论证不要求目标环上的 $G$ 可逆。

**a)** 对称性给出 $G_p=G_p^{\mathsf T}$，而 $d_{(p)}$ 的矩阵为 $C_pG_p$。于是 $d_{(n-p)}d_{(p)}$ 的矩阵为 $(\det G) C_{n-p}C_p=(-1)^{p(n-p)}\Delta I$。

**b)** 应用第一个公式再用 a)，
$$
\Phi_{(n-p)}(d_{(p)}x,d_{(p)}y)e
=d_{(p)}x\wedge d_{(n-p)}d_{(p)}y
=\Delta\,y\wedge d_{(p)}x
=\Delta\Phi_{(p)}(x,y)e.
$$
因此得到第二式。

**c)** 若 $x=x_1\wedge\cdots\wedge x_p\ne0$，则 $p$ 个线性泛函 $\ell_i=\Phi(-,x_i)$ 由非退化性线性无关，其公共核为 $F^0$。选择与它们对偶的 $p$ 个向量，再添上一组 $F^0$ 的基构成 $E$ 的基。在此基下，由 $w_p(-,d_{(p)}x)=\ell_1\wedge\cdots\wedge\ell_p$，$d_{(p)}x$ 恰是后 $n-p$ 个基向量外积的某个非零倍数，得结论。

**d)** 记 $J$ 为上横线，采用 $\Phi(x,y)=\varepsilon\overline{\Phi(y,x)}$。仍用外积公式定义 $d_{(p)}$，它成为 $J$-半线性，坐标为 $C_pG_p\bar x$。由于 $\bar G_p=\bar\varepsilon^{\,p}G_p^{\mathsf T}$，同一外积恒等式给出
$$
d_{(n-p)}d_{(p)}=(-1)^{p(n-p)}\bar\varepsilon^{\,p}\Delta I,\qquad
\Phi_{(n-p)}(d_{(p)}x,d_{(p)}y)=\Delta\,\overline{\Phi_{(p)}(x,y)}.
$$
后式由前式、外积公式和 $\bar\varepsilon^{\,p}\Phi_{(p)}(y,x)=\overline{\Phi_{(p)}(x,y)}$ 得到。c) 的构造不依赖对称性，仍适用。若顶次基是原基外积的单位倍 $c$，则各 $d_{(p)}$ 同时乘 $c$，复合和判别式分别都多一个 $c\bar c$（双线性时为 $c^2$）；这也涵盖 $n=0$ 的顶次基选择。

---
