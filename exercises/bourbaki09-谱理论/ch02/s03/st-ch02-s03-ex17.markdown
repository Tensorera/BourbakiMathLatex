## 题面

在第 II 章的所有习题中，我们按照 II，第 236 页推论 3，把 $R^{n}$（相应地，$(\mathbf{R}/\mathbf{Z})^{n}$、$Z^{n}$）的对偶与 $R^{n}$（相应地，$Z^{n}$、$(\mathbf{R}/\mathbf{Z})^{n}$）等同。对 $R^{n}$ 中的 x 与 y，我们记 $x \cdot y = \sum_{i} x_{i} y_{i}$。我们置 T = R/Z，并给 T 赋以其实 Lie 群结构（LIE，III，第 105 页，命题 11）。我们常把函数 f 的 Fourier 变换记作 $\widehat{f}$。

对每个 $p \geqslant 1$，我们把 $\mathrm{L}^p(\mathbf{R}_+)$ 与 $\mathrm{L}^p(\mathbf{R})$ 的一个闭子空间等同。设 $f \in \mathrm{L}^1(\mathbf{R}_+)$ 为由 $f(x) = 2e^{-x}$（对 $x \in \mathbf{R}_+$）定义的函数，并设 $g \in \mathrm{L}^1(\mathbf{R})$ 为满足 $g(x) = f(-x)$ 的函数。

**a)** 证明 $f + g = f * g$。

**b)** 设 A（相应地，B）为 $\mathrm{L}^{1}(\mathbf{R})$ 中由 f（相应地，由 f 与 g）生成的子代数。证明 A 在 $\mathrm{L}^{1}(\mathbf{R}_{+})$ 中稠密。（设 $h \in \mathrm{L}^{\infty}(\mathbf{R}_{+})$ 满足：$\langle h, f^{*n} \rangle = 0$（对每个整数 $n \geqslant 1$），其中 $f^{*n}$ 是 f 的 n 次迭次卷积；证明 Laplace 变换

$$
\mathrm{F} (z) = \int_ {0} ^ {+ \infty} e ^ {- x z} h (x) d x,
$$

对所有 $z \in C$（满足 $\mathcal{R}(z) > 0$）都有定义的这个变换为零。）推出 B 在 $\mathrm{L}^{1}(\mathbf{R})$ 中稠密。

**c)** 设 C 为 $\mathrm{L}^{1}(\mathbf{R})$ 的包含 A 的真闭子代数。我们有 $1 \in \mathrm{Sp}_{\mathrm{C}}(f)$。（证明：否则，a) 以及 C 中的全纯函数演算将蕴含 $g \in C$。）

**d)** 存在 C 的特征标 $\chi$ 使得 $\chi(f)=1$；我们有

$$
\chi (\varphi) = \int_ {0} ^ {+ \infty} e ^ {- x} \varphi (x) d x
$$

（对每个函数 $\varphi\in\mathrm{L}^{1}(\mathbf{R}_{+})$）。

**e)** 存在范数为 1 的测度 $\mu \in \mathcal{M}^1 (\mathbf{R})$，使得 $\chi (\varphi) = \int \widehat{\varphi} d\mu$（对每个函数 $\varphi \in \mathrm{C}$）。

**f)** $\mu$ 的 Fourier 变换是函数 $x \mapsto e^{-|x|}$。

**g)** 设 $\varphi \in \mathrm{C}$。对每个 $y > 0$，有

$$
\int_ {\mathbf {R}} \varphi (x) (e ^ {- | x + y |} - e ^ {- | x | - y}) d x = 0.
$$

（利用关系式 $\chi (\varphi *\psi) = \chi (\varphi)\chi (\psi)$（对 $\psi \in \mathrm{L}^1 (\mathbf{R}_+)$）。）

**h)** 我们有 $C = L^{1}(\mathbf{R}_{+})$。（于是，子代数 $L^{1}(\mathbf{R}_{+})$ 是 $L^{1}(\mathbf{R})$ 的极大闭子代数。）

## 解答

以角频率 $\xi$ 记 Fourier 变换，卷积代数中的幺元在单位化中记为 $1$。

**a)** 直接积分得到
$$
(f*g)(x)=\int_{\max(x,0)}^\infty 4e^{x-2t}dt
=2e^{-|x|}=f(x)+g(x)
$$
几乎处处成立。

**b)** 对 $x>0$，第 $n$ 次卷积幂是 $f^{*n}(x)=2^n x^{n-1}e^{-x}/(n-1)!$，可逐次卷积验证。若 $h\in L^\infty(\mathbf R_+)$ 消灭各卷积幂，其 Laplace 变换 $F$ 在 $\Re z>0$ 上全纯，且 $F^{(n-1)}(1)=0$ 对所有 $n\ge1$ 成立。这些导数可在积分内取，因为在半平面的紧子集上，固定次数的 $x$ 幂与指数衰减可支配积分。恒等定理给出 $F=0$。在任意直线 $\Re z=a>0$ 上，这是 $e^{-ax}h(x)1_{x\ge0}$ 的 Fourier 变换，故 Fourier 唯一性给出 $h=0$。Hahn–Banach 定理于是给出 $A$ 的所求稠密性。反射给出由 $g$ 生成的代数在 $L^1(\mathbf R_-)$ 中稠密。二者之和为全空间，故 $B$ 稠密。

**c)** 若 $1$ 不在 $f$ 关于 $C$ 的谱中，则 $1-f$ 在 $C$ 的单位化中可逆。a) 给出 $(1-f)*g=-f$，故 $g=-(1-f)^{-1}f\in C$。由 b) 遂 $C=L^1(\mathbf R)$，矛盾。

**d)** c) 给出 $C$ 的特征标 $\chi$，使 $\chi(f)=1$。在 $L^1(\mathbf R_+)$ 上，Laplace 求值 $L(\varphi)=\int_0^\infty e^{-x}\varphi(x)dx$ 是连续卷积特征标，且 $L(f)=1$。$L$ 与 $\chi$ 在 $f$ 的所有卷积幂上一致，故由 b) 在整个 $L^1(\mathbf R_+)$ 上一致。

**e)** 由于两个代数中的卷积幂及范数相同，对 $\varphi\in C$ 有
$$
|\chi(\varphi)|\le r_C(\varphi)=r_{L^1(\mathbf R)}(\varphi)=\|\widehat\varphi\|_\infty.
$$
在 Fourier 像上这是范数至多 $1$ 的泛函。d) 中取集中在 $0$ 右侧并趋于 $0$ 的非负积分 $1$ 的示性平均，得到 $\chi(\varphi)\to1$ 且 $\|\widehat\varphi\|_\infty=1$，故该泛函范数恰为 $1$。经 Hahn–Banach 延拓到 $C_0(\mathbf R)$，再用 Riesz 表示定理，得到所求测度 $\mu$，范数为 $1$。

**f)** 写 $m(x)=\int e^{-ix\xi}d\mu(\xi)$。由 d)、e) 与 Fubini，对全部 $\varphi$ 支持在 $\mathbf R_+$，有 $\int_0^\infty\varphi(x)(m(x)-e^{-x})dx=0$。连续性给出 $m(x)=e^{-x}$ 对 $x\ge0$ 成立。特别地 $\mu(\mathbf R)=1=\|\mu\|$，这使 $\mu$ 为正测度。故 $m(-x)=\overline{m(x)}$，即 $m(x)=e^{-|x|}$。

**g)** 在 $\chi(\varphi*\psi)=\chi(\varphi)\chi(\psi)$ 中取支撑在 $\mathbf R_+$ 的 $\psi$。以 f) 与 Fubini 展开，得到
$$
\int_0^\infty\psi(y)\int_{\mathbf R}\varphi(x)
       \bigl(e^{-|x+y|}-e^{-|x|-y}\bigr)\,dx\,dy=0.
$$
内积分为 $y$ 的连续函数，故它对每个 $y>0$ 为零。

**h)** g) 的内积分中 $x\ge0$ 的部分逐点抵消。令 $v(t)=\varphi(-t)$（$t>0$），在负半轴补零。于是对 $y>0$，
$$
(e^{-|\cdot|}*v)(y)=e^{-y}\int_0^\infty v(t)e^{-t}\,dt.
$$
分布意义下 $(1-d^2/dy^2)e^{-|y|}=2\delta_0$，因为该函数在两个半轴满足齐次方程，其一阶导数在零处的跳跃为 $-2$。在 $(0,\infty)$ 上对此等式应用 $1-d^2/dy^2$，得到 $2v=0$。故 $\varphi$ 几乎处处在负半轴消失，$C\subset L^1(\mathbf R_+)$。b) 给出反向包含，故 $C=L^1(\mathbf R_+)$。

---
