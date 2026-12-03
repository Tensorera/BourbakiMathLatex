## 题面

我们用 L 表示微分算子

$$
\mathrm{L} = - i \partial_ {1} + \partial_ {2} - 2 (x _ {1} + i x _ {2}) \partial_ {3}
$$

它是 $\mathbf{R}^{3}$ 上阶为 1 的算子，其中 $(x_{1}, x_{2}, x_{3})$ 是 $\mathbf{R}^{3}$ 的典范基的对偶基，诸 $x_{i}$ 被视为 $\mathbf{R}^{3}$ 上的多项式（“卢伊算子”）。

**a)** 设 U 是 $\mathbf{R}^3$ 中 0 的开邻域。存在函数 $\varphi \in \mathcal{D}(\mathrm{U})$ 使得 $\varphi(0) = 1$ 并且 $\mathrm{L}(\varphi)$ 在含于 U 的 0 的邻域 V 中为零。（利用柯西–柯瓦列夫斯卡娅定理。）

**b)** 设 $u \in \mathcal{C}^{\infty}(\mathrm{U})$ 是满足 $\mathrm{L}(u) = 0$ 且 $u(0) = 0$ 的函数。假设存在 $\delta > 0$ 使得 $\mathcal{R}(u(x)) < -2\delta$ 对 $x \in U - V$ 成立。我们令 $v_{t} = \varphi \exp(t(u + \delta))$。我们有 $v_{t} \in \mathcal{C}^{\infty}(\mathrm{U})$ ，并且 $\mathrm{L}(v_{t})$ 在 $\mathcal{D}(\mathrm{U})$ 中趋于 0 当 $t \to +\infty$ 时。

**c)** 设 F 是由这样的函数 $f \in \mathcal{C}^{\infty}(U)$ 组成的空间：$\partial^{\alpha}f$ 对每个 $\alpha \in N^{3}$ 在 U 上有界。空间 F 赋有半范数 $q_{\alpha}(f) = \sup_{x \in U} |\partial^{\alpha}f|$ 后是弗雷歇空间。

$d)$ 设 $\psi\in\mathcal{D}(\mathbf{R}^{3})$ 。用 $f_{t}$ 表示函数 $x\mapsto t^{3}\psi(tx)$ 到 U 的限制。我们有 $f_{t}\in\mathrm{F}$ 对 $t\geqslant1$ ，并且存在实数 $c\geqslant0$ ，使得 $q_{\alpha}(f_{t})\leqslant ct^{|\alpha|+3}$ 对所有 $\alpha\in\mathbf{N}^{3}$ 以及每个 $t\geqslant1$ 。

**e)** 对每个 $t \geqslant 1$ ，我们用 $\lambda_{t}$ 表示 F 上的线性形式 $f \mapsto \int_{U} fv_{t}$。它是连续的，并且对充分大的 t，我们有

$$
\lambda_ {t} (f _ {t}) = e ^ {\delta t} \left(\int_ {\mathrm{U}} \psi (x) \exp \left(\sum_ {j = 1} ^ {3} \xi_ {j} x _ {j}\right) d x _ {1} d x _ {2} d x _ {3} + \varepsilon (t)\right)
$$

其中 $\xi_{j} = \partial_{j}u(0)$ ，并且 $\varepsilon (t)\to 0$ 当 $t\rightarrow +\infty$。

$f)$ 假设 $(\xi_j) \neq 0$ ；存在 $f \in \mathrm{F}$ 使得积分 $\int_{\mathrm{U}} f v_t$ 当 $t \to +\infty$ 时不是有界的。（若该论断不真，则利用上一问题与巴拿赫–斯坦豪斯定理得出矛盾。）

$g)$ 诸函数 $v_{t}$ 在 $\mathcal{D}'(\mathrm{U})$ 中不收敛于 0 当 $t\to+\infty$ 时。$h)$ 设 $\xi=(0,0,\xi_{3})\in\mathbf{R}^{3}$ 满足 $\xi_{3}<0$。存在 $\mathbf{R}^{3}$ 中 0 的邻域 U 以及函数 $u\in\mathcal{C}^{\infty}(\mathrm{U})$ ，使得 $\mathrm{L}(u)=0$ 且 $u(0)=0$ ，并满足问题 $b)$ 与 $f)$ 的条件。（利用柯西–柯瓦列夫斯卡娅定理。）

**i)** 设 $(v_{t})$ 是 $\mathcal{D}(\mathrm{U})$ 中满足 $\mathrm{L}(v_{t})\to0$ 的函数，并设 $f\in\mathcal{D}(\mathrm{U})$ 使得 $\int_{\mathrm{U}}fv_{t}$ 不是有界的当 $t\to+\infty$ 时（问题 g)）；方程 Lv=f 没有解 $v\in\mathcal{D}'(\mathrm{U})$ （“卢伊定理”）。（注意 L 的形式伴随与 L 一致。）

## 解答

**(a)** 取 $\varphi\in C_c^\infty(U)$ 在 $0$ 的一个邻域 $V$ 内恒等于一。因为 $L$ 没有零阶项，$L\varphi=0$ 在 $V$ 上成立。

**(b)** 乘积法则以及 $Lu=0$ 给出 $Lv_t=(L\varphi)e^{t(u+\delta)}$。其支撑在固定紧集 $\operatorname{supp}(L\varphi)$ 内，且该集上 $\operatorname{Re}(u+\delta)\le-\delta$。每个固定阶数的导数只再引入一个关于 $t$ 的多项式界，故其测试函数拓扑极限为零。

**(c)** 对全部 $q_\alpha$ 的 Cauchy 列，各阶导数均在 $U$ 上一致收敛为有界连续函数。逐个紧包含的坐标盒应用微积分基本定理，可知这些极限是零阶极限的相应导数。故 $F$ 完备，而半范数族可数且分离，故为 Fréchet 空间。

**(d)** 直接求导得 $q_\alpha(f_t)\le c_\alpha t^{|\alpha|+3}$，其中 $c_\alpha=\|\partial^\alpha\psi\|_\infty$，对任何有限组 $\alpha$ 可取共同常数。原题声称对全部 $\alpha$ 有一个常数，一般错误：令 $t$ 足够大以使 $tU$ 含 $\operatorname{supp}\psi$，这会迫使全部阶导数具有共同的上确界界，从而 $\psi$ 实解析（Taylor 余项由相应阶阶乘控制）。紧支撑解析函数只能为零。

**(e)** $\lambda_t$ 由 $q_0(f)\|v_t\|_1$ 控制，故连续。在积分中置 $y=tx$。当 $t$ 足够大时，$\operatorname{supp}\psi\subset tU$；在这一固定紧集上 $\varphi(y/t)\to1$、$t u(y/t)\to\sum_j\xi_j y_j$ 一致，故
$$
\lambda_t(f_t)=e^{\delta t}\left(\int_{\mathbb R^3}\psi(y)e^{\sum_j\xi_jy_j}\,dy+o(1)\right).
$$
若依题面将积分写在 $U$ 内，只需取 $\operatorname{supp}\psi\subset U$，后续证明采用这一选择。

**(f)** 选非负且非零的 $\psi$，其支撑充分靠近零，使 (e) 的极限积分非零。若每个 $\lambda_t(f)$ 当 $t\to\infty$ 都有界，则它在整个 $t\ge1$ 上有界（紧的参数区间上连续）。一致有界原理给出 $\lambda_t$ 的共同估计 $C\max_{|\alpha|\le m}q_\alpha$。对 $f_t$，(d) 使此界至多按 $t^{m+3}$ 增长，而 (e) 使绝对值至少按正值倍数的 $e^{\delta t}$ 增长，矛盾。证明甚至不需要 $\xi\ne0$，只要 (b) 的条件成立。

**(g)** 对 (f) 得到的 $f\in F$，取固定 $\chi\in\mathcal D(U)$ 在 $\operatorname{supp}\varphi$ 上等于一。则 $f\chi\in\mathcal D(U)$，且与 $v_t$ 配对的值不变，故该族分布不收敛到零，其在这一测试函数上的值还无界。

**(h)** 给出一个保留题设实梯度的显式构造。令 $z=x_1+i x_2$、$w=x_3+i|z|^2$。直接求导得 $Lw=0$，因为 $Lx_3=-2z$、$L|z|^2=-2iz$。在上半圆 $|\zeta|=1,\ \operatorname{Im}\zeta\ge0$ 上，取
$$
G(\zeta)=\exp\bigl(N(i\zeta-\zeta^2/4)\bigr).
$$
若 $y=\operatorname{Im}\zeta$，则指数实部为 $N(-y-1/4+y^2/2)\le-N/4$。故 $F(\zeta)=-(1-G(\zeta))^2+\xi_3\zeta G(\zeta)$ 在该半圆上一致趋于 $-1$ 当 $N\to\infty$。取一个充分大的固定 $N$；由连续性，$\operatorname{Re}F<-1/3$ 在上半平面内该半圆的某个环带上成立。取足够小的 $\eta>0$，令 $U=\{|w|<1+\eta\}$，$V=\{|w|<1-\eta\}$，并在 (a) 取支撑在 $U$ 内而在 $V$ 等于一的截断。因为 $\operatorname{Im}w\ge0$，故 $u=F(w)$ 满足 (b) 的负性（例如可取 $\delta=1/7$）。又 $L u=0$，$F(0)=0$，$F'(0)=\xi_3$，所以 $u(0)=0$，梯度为 $(0,0,\xi_3)\ne0$，符合 (f)。

**(i)** 相对于分布使用的双线性测试配对，$L$ 的形式转置为 $-L$，因为各微分系数的散度为零。若存在 $Lv=f$，则 $\int f v_t=-\langle v,Lv_t\rangle\to0$，与题设无界矛盾。这给出 Lewy 不可解性。

---
