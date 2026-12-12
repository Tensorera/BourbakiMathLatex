## 题面

**a)** 设 $\nu$ 为单位圆 $\mathbf{U}: |z| = 1$（在 $\mathbf{C}$ 中）上的正测度，$\mu$ 为复测度 $j \cdot \nu$，其中 $j: z \mapsto z$ 是 $\mathbf{U}$ 到 $\mathbf{C}$ 中的典范单射，于是 $|\mu| = \nu$。设 $\rho$ 为 $\nu$ 在典范局部同胚 $\varphi: t \mapsto e^{it}$（由 $\mathbf{R}$ 到 $\mathbf{U}$ 上）下的逆像（§6, No. 6）。设 A 为 $\nu$ -可测的 $\mathbf{U}$ 子集；若 $\mu(A) = |\mu(A)|e^{i\omega}$，证明 $|\mu(A)| \leqslant \left|\int_{\omega - \pi/2}^{\omega + \pi/2} e^{i\theta} d\rho(\theta)\right|$。

**b)** 由 $a$ 推出：当 A 跑遍 $\mu$ -可测的 $\mathbf{U}$ 子集所成之集时，有

$$
\begin{array}{l} \sup _ {\mathrm{A}} | \mu (\mathrm{A}) | \geqslant \sup _ {\omega} \left| \int_ {\omega - \pi / 2} ^ {\omega + \pi / 2} \mathcal {R} \big (e ^ {i (\theta - \omega)} \big) d \rho (\theta) \right| \\ \geqslant \frac {1}{2 \pi} \int_ {0} ^ {2 \pi} d \omega \int_ {\omega - \pi / 2} ^ {\omega + \pi / 2} \mathcal {R} \big (e ^ {i (\theta - \omega)} \big) d \rho (\theta) \end{array}
$$

并由此外推出

$$
\sup _ {A} | \mu (A) | \geqslant \frac {1}{\pi} \| \mu \|\tag{*}
$$

（借助 Lebesgue--Fubini 定理计算最后一个积分）。

**c)** 证明不等式 (*) 对局部紧空间 X 上的每个有界复测度都成立，其中 A 跑遍 X 的 $\mu$ -可测子集所成之集。（设 $\mu = h \cdot |\mu|$，其中 h 取值于 U。考察 U 上的像测度 $\nu = h(|\mu|)$，并证明 $h(\mu) = j \cdot \nu$；然后对 $h(\mu)$ 应用 b)。）

## 解答

**a)** 写 $H_\omega=\{z\in\mathbf U:\operatorname{Re}(e^{-i\omega}z)\ge0\}$。因 $\operatorname{Re}(e^{-i\omega}z)$ 在 $H_\omega$ 外非正，在其中非负，
\[
|\mu(A)|=\int_A\operatorname{Re}(e^{-i\omega}z)\,d\nu
\le\int_{H_\omega}\operatorname{Re}(e^{-i\omega}z)\,d\nu
\le|\mu(H_\omega)|.
\]
长度 $\pi$ 的闭弧上，指数映射一一对应，且 $\rho$ 的定义给 $\mu(H_\omega)=\int_{\omega-\pi/2}^{\omega+\pi/2} e^{i\theta}\,d\rho$。

**b)** 记 $R(\omega)=\int_{\mathbf U}\max(\operatorname{Re}(e^{-i\omega}z),0)\,d\nu(z)$。由 **a)** 中的估计，$R(\omega)\le|\mu(H_\omega)|$，且它等于题面短弧上的实部积分，非负。其上确界至少为平均值。对固定 $z=e^{i\phi}$，
\[
\frac1{2\pi}\int_0^{2\pi}\max(\cos(\phi-\omega),0)\,d\omega
=\frac1{2\pi}\int_{-\pi/2}^{\pi/2}\cos v\,dv=\frac1\pi.
\]
由 Fubini，$R$ 的平均值等于 $\nu(\mathbf U)/\pi=\|\mu\|/\pi$。

**c)** 取极分解 $\mu=h|\mu|$，可择代表使 $h$ 到处取值于 $\mathbf U$。可测像 $\nu=h_*|\mu|$ 是有限正测度，且对任意有界可测 $\varphi$，
\[
\int\varphi\,d(h_*\mu)=\int\varphi(h(x))h(x)\,d|\mu|(x)=\int\varphi(z)z\,d\nu(z).
\]
故 $h_*\mu=j\nu$，其范数为 $\nu(\mathbf U)=\|\mu\|$。圆上任一 $\nu$ 可测集的逆像为 $|\mu|$ 可测，且二者所得复测度值相同。把 **b)** 用于 $h_*\mu$，得到所求的下界。

---
