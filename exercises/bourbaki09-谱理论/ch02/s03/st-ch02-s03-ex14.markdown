## 题面

在第 II 章的所有习题中，我们按照 II，第 236 页推论 3，把 $R^{n}$（相应地，$(\mathbf{R}/\mathbf{Z})^{n}$、$Z^{n}$）的对偶与 $R^{n}$（相应地，$Z^{n}$、$(\mathbf{R}/\mathbf{Z})^{n}$）等同。对 $R^{n}$ 中的 x 与 y，我们记 $x \cdot y = \sum_{i} x_{i} y_{i}$。我们置 T = R/Z，并给 T 赋以其实 Lie 群结构（LIE，III，第 105 页，命题 11）。我们常把函数 f 的 Fourier 变换记作 $\widehat{f}$。

设 E 为 $R^{n}$ 的闭子集。假设存在 E 的一个内点 p，使得每条过 p 的直线与 E 的边界至多交于两点。则恰存在 $L^{1}(\mathbf{R}^{n})$ 的唯一闭理想 I 使得 $\mathcal{F}(f)$ 在 E 上为零。（把 f 看作 f 经以 p 为中心的位似所得到的函数在 $L^{1}(\mathbf{R}^{n})$ 中的极限。）

## 解答

把题意中的唯一性理解为闭理想的零点集等于 $E$。即使作此理解，题设的直线交点条件也不充分。法文原版 II.314 页同样写的是整条直线。

**反例。** 在 $\mathbf R^3$ 取 $p=0$，并设
$$
E=\{y:y_1\le1/2\}\ \cup\ \{y:|y|=1,\ y_1\ge3/4\}.
$$
$p$ 是内点。过 $0$ 的直线与平面 $y_1=1/2$ 至多有一个交点，与所取球冠也至多有一个交点，故满足题设。记 $J_0$ 为所有 Fourier 支集紧且与 $E$ 不交的 $L^1$ 函数的闭包。它是闭理想，由局部截断知 $V(J_0)=E$。记 $J_E$ 为所有 Fourier 变换在 $E$ 上消失的元素，亦有零点集 $E$。

在球面上选非零的非负光滑函数 $w$，支集含在 $y_1>3/4$ 中，令 $\nu=w\,d\sigma$，其中 $\sigma$ 是球面面积测度。$\widehat\nu(t)=O((1+|t|)^{-1})$，可直接如下证明。对 $\theta=t/|t|$，按纬度 $r=\theta\cdot y$ 积分，球面积元为 $dr\,d\varphi$。$w$ 对方位角的积分 $W_\theta(r)$ 一致有界，且其导数的绝对值至多 $C/\sqrt{1-r^2}$，因为纬度参数化的 $r$ 导数有此界。故对 $\int_{-1}^1 e^{-2\pi i|t|r}W_\theta(r)dr$ 分部积分所得界与 $\theta$ 无关。

于是 $b(t)=t_1\widehat\nu(t)$ 有界，且对 Schwartz 函数 $f$，
$$
\int f(t)b(t)dt=-\frac1{2\pi i}\int \partial_1\widehat f(y)d\nu(y).
$$
$b$ 也消灭 $J_0$。事实上，若 $u\in L^1$ 的 Fourier 支集 $K$ 紧且避开 $E$，可取 $\psi\in\mathcal S$，使 $\widehat\psi$ 为支集避开 $E$ 且在 $K$ 上等于 $1$ 的光滑截断。$u=u*\psi$，并可用 $\mathcal S$ 中的 $u_j$ 在 $L^1$ 中逼近 $u$。则 $u_j*\psi$ 为 Schwartz 函数，Fourier 变换于 $E$ 邻域为零，故上式为零。取极限便知 $b$ 消灭 $u$ 及 $J_0$。但若取 $\widehat f(y)=(|y|^2-1)\eta(y)$，其中 $\eta\in C_c^\infty$ 在 $\operatorname{supp}w$ 等于 $1$ 并在 $y_1\le1/2$ 一带为零，则 $f\in J_E$，而 $\int\partial_1\widehat f\,d\nu=\int 2y_1\,d\nu>0$。故 $J_0\ne J_E$。

**位似证明适用的条件。** 若加强为 $p+r(E-p)\subset\operatorname{int}E$ 对每个 $0<r<1$ 成立，则题给提示得到唯一性。平移到 $p=0$。对 $f\in J_E$，令 $f_r(t)=r^{-n}f(t/r)$，则 $\widehat f_r(y)=\widehat f(ry)$。由加强的条件，$\widehat f_r$ 在含 $E$ 的开集 $r^{-1}\operatorname{int}E$ 为零。故对任一零点集为 $E$ 的闭理想，II.252 页命题 2 给出 $f_r$ 属于它。由 $f_r\to f$ 在 $L^1$ 中成立，$J_E$ 是唯一的这种理想。

---
