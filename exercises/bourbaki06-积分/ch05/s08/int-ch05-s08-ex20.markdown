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

---
