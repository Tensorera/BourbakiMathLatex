## 题面

在本习题中我们假设条件 (i) 至 (iv) 成立。 a) 我们固定 $x_0 \in \mathring{\mathrm{C}}$ 。对 $\lambda \in \mathrm{U}_f$ ，令 $\mathrm{A}(\lambda) = \inf \{\mathrm{M} \in \mathbf{R}_+ \mid x(\lambda) \preccurlyeq_{\mathrm{C}} \mathrm{M}x_0\}$ 。设 $\mathrm{C}_0 \in \mathbf{R}_+$ 满足 $f \preccurlyeq_{\mathrm{C}} \mathrm{C}_0 u(x_0)$ 。对每个 $\lambda$ （$\mathrm{U}_f$ 中的），区间 $[\lambda, \lambda + \mathrm{C}_0 / \mathrm{A}(\lambda)[$ 包含于 $\mathrm{U}_f$ （参见习题 26 的问题 $d$ )）。

**b)** 由此推出：函数 $\lambda \mapsto \mathrm{A}(\lambda)$ 趋于 $+\infty$ （当 $\lambda \in \mathrm{U}_f$ 趋于 $\lambda_{\mathrm{m}}$ 时）。

对每个 $\lambda$ （$\mathrm{U}_f$ 中的），定义 $\hat{x} (\lambda) = x(\lambda) / \mathrm{A}(\lambda)$ 。

我们现在假设条件 (vi) 成立。

**c)** 证明映射 $\hat{x}$ 的值集有一个聚点 $x_{\mathrm{m}}$ 满足

$$
0 \preccurlyeq_ {\mathrm{C}} x _ {\mathrm{m}} \preccurlyeq_ {\mathrm{C}} x _ {0} \quad \text {and} \quad x _ {\mathrm{m}} = \lambda_ {\mathrm{m}} u (x _ {\mathrm{m}}).
$$

**d)** 证明 $x_{m} \neq 0$ 。（若 $x_{m} = 0$ ，设 U 是 E 中 0 的一个邻域，使得 $x_{0} + U \subset C$ ；则对每个 $\mu \geqslant 0$ ，将存在一个序列 $(\lambda_{n})$ （$U_{f}$ 中的），收敛于 $\lambda_{m}$ ，使 $x_{0} - \mu \hat{x}(\lambda_{n}) \succsim_{C} 0$ ，这与 $A(\lambda)$ 的定义矛盾。）

**e)** 设 $y \in \mathrm{C} - \{0\}$ 满足 $y = \lambda_{\mathrm{m}} u(y)$ 。置 $\theta = \sup \{\gamma \mid \gamma y \preccurlyeq_{\mathrm{C}} x_{\mathrm{m}}\}$ 。我们有 $\theta \in \mathbf{R}_{+}^{*}$ 且 $x_{\mathrm{m}} = \theta y$ 。（我们有 $\theta y \preccurlyeq_{\mathrm{C}} x_{\mathrm{m}}$ 与 $\theta y = \lambda_{\mathrm{m}} u(\theta y)$ ；若 $x_{\mathrm{m}} \neq \theta y$ ，则将有 $x_{\mathrm{m}} - \theta y \succ_{\mathrm{C}} 0$ ，且存在 $\varepsilon > 0$ 使 $x_{\mathrm{m}} - \theta y \succcurlyeq_{\mathrm{C}} \varepsilon y$ ，这与 $\theta$ 的定义矛盾。）

**f)** 设 $y \in C - \{0\}$ 与 $\mu \in R$ 满足 $y = \mu u(y)$ 。则 $\mu = \lambda_{m}$ 。（注意 $0 < \mu$ 且 $\mu \geqslant \lambda_{m}$ ；若有 $\mu > \lambda_{m}$ ，令 $\theta = \sup\{\gamma \mid \gamma x_{m} \preccurlyeq_{C} y\}$ ；则将有 $\theta \in R_{+}^{*}$ ，进而 $\theta x_{m} \preccurlyeq_{C} y$ ，于是 $\theta x_{m} = \lambda_{m} u(\theta x_{m}) \prec_{C} \mu u(\theta x_{m}) \preccurlyeq_{C} \mu u(y) = y$ ，这与 $\theta$ 的定义矛盾。）

## 解答

a) 应取常数 $c>0$ 满足 $c u(x_0)\le f$。因 $f$ 是内点，这样的 $c$ 存在。$A(\lambda)$ 的下确界因锥闭而取到，且尖性使它正。于是 $u(x(\lambda))\le A(\lambda)u(x_0)$。若 $0\le\delta<c/A(\lambda)$，则
$$
x(\lambda)-(\lambda+\delta)u(x(\lambda))
=f-\delta u(x(\lambda))\ge (1-\delta A(\lambda)/c)f ,
$$
用习题 26 e) 得 $\lambda+\delta\in U_f$。原常数条件可任取 $C_0$ 极大，不能给任意大的步长。例如一维恒等算子与 $f=x_0=1$ 即反驳。

b) 上式给 $\lambda_m-\lambda\ge c/A(\lambda)$，所以 $A(\lambda)\to\infty$。

c)、d) 对归一化族有 $0\le\hat x(\lambda)\le x_0$、$\hat x(\lambda)=\lambda u(\hat x(\lambda))+f/A(\lambda)$。若该族如 (vi) 假设相对紧，沿 $\lambda_n\to\lambda_m$ 取收敛子列，传到极限即得 c)。若极限为零，则对充分大的 $n$ 有 $x_0-2\hat x(\lambda_n)\in C$，即 $x(\lambda_n)\le A(\lambda_n)x_0/2$，违背最小性。因此非零，由 (iii) 为内点。严格按 (vi) 的字面，它要求所有小误差的解族都相对紧，实际过强。一旦已有该特征向量，令 $z_\lambda=(\lambda_m-\lambda)^{-1/2}x_m$、$\varepsilon_\lambda=(1-\lambda/\lambda_m)z_\lambda$，则 $\varepsilon_\lambda\to0$ 而解 $z_\lambda$ 无界。c)、d) 实际仅需所构造的归一化族相对紧，后两问按此有意义的版本讨论。

e) 若 $u$ 线性（或另假设非零正差会变为严格内点差），题给结论成立。对两个内点，$\theta=\sup\{\gamma:\gamma y\le x_m\}$ 有限正且取到，有限性由尖锥，正性由内点。若差非零，线性情形 $x_m-\theta y=\lambda_m u(x_m-\theta y)$ 由 (iii) 是内点，故可提高 $\theta$，矛盾。仅齐次、单调、把非零正向量送到内部，不足以给差的严格性。例如正象限上 $u(x,y)=(\max(x,\epsilon y),\max(y,\epsilon x))$，$0<\epsilon<1$，满足 (i)–(v)，对 $f=(1,1)$ 临界值为 1，且在 $\epsilon\le x/y\le1/\epsilon$ 的不同内点射线上都固定。归一化族在此确实相对紧，但不能推出唯一射线。

f) 若 $y=\mu u(y)\ne0$ 且 $y\in C$，尖性给 $\mu>0$，并由习题 26 i) 得 $\mu\ge\lambda_m$。若大于，取最大 $\theta>0$ 使 $\theta x_m\le y$（同理存在且有限）。则
$$
\theta x_m=\lambda_m u(\theta x_m)\prec_C\mu u(\theta x_m)\le_C\mu u(y)=y,
$$
因为 $u(\theta x_m)$ 为内点。可增大 $\theta$，矛盾。此证明不需要 e) 的附加线性条件。

---
