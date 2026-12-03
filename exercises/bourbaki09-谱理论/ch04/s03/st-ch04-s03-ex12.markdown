## 题面

**a)** 对所有整数 $n \in \mathbf{N}$ 与 $k \in \mathbf{N}$ ，以及每个实数 $p \geqslant 1$ ，我们有 $\mathrm{W}^{k,p}(\mathbf{R}^n) = \mathrm{W}_0^{k,p}(\mathbf{R}^n)$ 。

**b)** 设 $p \geqslant 1$ 是实数。设 $U \subset R^{2}$ 是由 $(x, y) \in \mathbf{R}^{2}$ （满足 0 < | x| < 1 与 0 < y < 1）组成的集。特征函数 $\varphi$ （$U \cap (\mathbf{R}_{+}^{*} \times \mathbf{R})$ 的）属于 $W^{1,p}(U)$ ；若 $\varepsilon > 0$ 充分小，则不存在 $C^{1}$ 类的函数 f （在 $\overline{U}$ 的邻域中）使得 $\|f - \varphi\|_{1,p} < \varepsilon$ 。

## 解答

**(a)** 取 $\chi\in\mathcal D(\mathbb R^n)$，在单位球附近为 $1$，写 $\chi_R(x)=\chi(x/R)$。对 $f\in W^{k,p}(\mathbb R^n)$，Leibniz 式给 $\chi_R f\to f$ 于 $W^{k,p}$。没有导数落在 $\chi_R$ 的项由 $\partial^\alpha f$ 的 $L^p$ 尾部趋零；有正阶导数落在 $\chi_R$ 的项则含 $R^{-|\beta|}$，乘上 $\partial^{\alpha-\beta}f$ 的有限范数即可估计。每个 $\chi_R f$ 紧支撑，再与近似恒等核卷积，得紧支撑光滑的 $W^{k,p}$ 近似，故 $W_0^{k,p}=W^{k,p}$。

**(b)** $\varphi$ 分别在两个连通分支上恒为 $1$ 与 $0$，故其所有一阶弱导数在 $U$ 上均为零。因 $U$ 有限测度，$\varphi\in W^{1,p}(U)$。对 $[0,1]$ 上的 $C^1$ 函数 $h$，基本微积分和 Hölder 估计给
$$
|h(0)|\le\int_0^1(|h(x)|+|h'(x)|)\,dx
\le\|h\|_p+\|h'\|_p.
$$
固定 $0<y<1$，在右半区应用于 $h=f(\cdot,y)-1$，在左半区反射后应用于 $h=f(\cdot,y)$。同一个迹值 $f(0,y)$ 满足 $|f(0,y)-1|+|f(0,y)|\ge1$。对 $y$ 取 $L^p$ 范数，用 Minkowski 及 Fubini，有
$$
1\le
\|f-\varphi\|_{L^p(U_+)}+\|f-\varphi\|_{L^p(U_-)}
+\|\partial_x f\|_{L^p(U_+)}+\|\partial_x f\|_{L^p(U_-)}.
$$
右侧由固定倍数的 $\|f-\varphi\|_{1,p}$ 控制，因此该范数有正下界。

---
