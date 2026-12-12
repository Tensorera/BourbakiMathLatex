## 题面

设 G 为局部紧群，β 为 G 上的一个左 Haar 测度；以下按语言上的滥用，把 β-可积的数值函数与它们在 L¹(G,β) 中的类等同起来；对 Lᵖ(G,β) 同样滥用。

**a)** 设 $A$ 是 Banach 空间 $\mathrm{L}^1(\mathrm{G},\beta)$ 的一个连续自同态，使得对每个 $s \in \mathrm{G}$ 都有 $A(f*\varepsilon_s) = A(f)*\varepsilon_s$ （对所有 $f \in \mathrm{L}^1(\mathrm{G},\beta)$ ）。证明：于是对每个函数 $g \in \mathcal{K}(\mathrm{G})$ 都有 $A(f*g) = A(f)*g$ （注意 $s \mapsto g(s)A(f*\varepsilon_s)$ 是 $\beta$ -可积的映射（$\mathrm{G}$ 到 $\mathrm{L}^1(\mathrm{G},\beta)$ 中的））；反之亦然。由此推出：存在唯一的有界测度 $\mu$ （$\mathrm{G}$ 上的），使得 $A(f) = \mu *f$ 对所有 $f \in \mathrm{L}^1(\mathrm{G},\beta)$ 成立，且 $\| A\| = \| \mu \|$ 。（用 No. 7 的命题 19 的记号，取 $A(f_{\mathrm{V}}*g)$ 的极限（关于比 $\mathfrak{B}$ 的截口滤子更细的一个超滤子），并利用 $\mathcal{M}^1(\mathrm{G})$ 的单位球对弱拓扑 $\sigma (\mathcal{M}^1(\mathrm{G}),\overline{\mathcal{K}(\mathrm{G})})$ 的紧性。）

**b)** 设 $\mu$ 是 G 上的一个有界测度；直接证明连续自同态 $\pmb{\gamma}(\mu): f \mapsto \mu * f$ （$\mathrm{L}^{\infty}(\mathrm{G},\beta)$ 的）的范数等于 $\| \mu \|$ 。（化归到 $\mu$ 具有紧支集且关于 $|\mu|$ 具有连续密度的情形。）由此重新推出连续自同态 $\pmb{\gamma}(\mu): f \mapsto \mu * f$ （$\mathrm{L}^{1}(\mathrm{G},\beta)$ 的）的范数等于 $\| \mu \|$ 。

**c)** 假设 G 是紧的且 $\mu$ 是正的。证明对 $1 < p < +\infty$ ，连续自同态 $\gamma(\mu): f \mapsto \mu * f$ （$\mathrm{L}^{p}(\mathrm{G}, \beta)$ 的）的范数等于 $\|\mu\|$ 。

**d)** 取 G 为 3 阶循环群。给出 G 上一个测度 $\mu$ 的例子，使得自同态 $\pmb{\gamma}(\mu)$ （$\mathrm{L}^p (\mathrm{G},\beta)$ 的）的范数严格小于 $\| \mu \|$ （对 $1 < p < +\infty$ ）。

## 解答

**a)** 以测度记号理解 $f*\varepsilon_s$ 为推前的密度；这族右平移算子在 $L^1$ 中等距、强连续。对 $g\in\mathcal K(G)$，有 $f*g=\int g(s)(f*\varepsilon_s)\,d\beta(s)$，为 $L^1$ 值积分。故与所有右移交换的 $A$ 也与这些右卷积交换。反过来，取积分为一的非负紧支承连续密度，令支集缩向 $s$。右卷积算子应用于任一固定 $L^1$ 函数，强趋于右卷积 $\varepsilon_s$，由右移强连续性和平均估计得到。取极限即可回推。

取紧支承连续的非负近似单位 $u_i$，Haar 积分一且支集缩向 $e$。测度 $A(u_i)\beta$ 变差至多 $\|A\|$，故有 $C_0(G)$ 弱星聚点 $\mu$，满足 $\|\mu\|\le\|A\|$。对 $g\in\mathcal K(G)$，
$$
A(u_i)*g=A(u_i*g)\longrightarrow A(g)\quad\text{于 }L^1.
$$
沿给出 $\mu$ 的子网，左边的密度测度淡趋于 $(\mu*g)\beta$，因为固定紧支承测度 $g\beta$ 的右卷积把 $C_0$ 测试函数变为 $C_0$ 测试函数。因此 $A(g)=\mu*g$。由 $\|\mu*g\|_1\le\|\mu\|\|g\|_1$ 和密度性推广到所有 $g\in L^1$，且得 $\|A\|\le\|\mu\|$。唯一性由 $\mu*(u_i\beta)\to\mu$ 淡收敛得到。

**b)** $L^\infty$ 算子范数显然至多 $\|\mu\|$。按变差范数的对偶刻画，任给 $\epsilon>0$ 可取 $g\in C_c(G)$、$\|g\|_\infty\le1$ 使 $|\mu(g)|>\|\mu\|-\epsilon$。取 $f(x)=g(x^{-1})$，则连续的 $\mu*f$ 在 $e$ 处的值就是 $\mu(g)$。因 Haar 全支承，其本性范数至少是这个值的绝对值。故 $L^\infty$ 算子范数等于 $\|\mu\|$。另一方面，$L^1$ 上的算子转置是 $L^\infty$ 上与 $\check\mu$ 左卷积的算子（取双线性对偶，应用左 Haar 换元）。转置范数相同且 $\|\check\mu\|=\|\mu\|$，得 $L^1$ 的结论。

**c)** 对所有 $p$，Minkowski 给上界 $\|\mu\|$。在紧群上，常数函数 $1$ 属 $L^p$ 且 $(\mu*1)(x)=\mu(G)=\|\mu\|$，给出下界。

**d)** 设 $a$ 生成三阶循环群，取 $\mu=\varepsilon_e+\varepsilon_a-\varepsilon_{a^2}$。若卷积的范数达到 $3=\|\mu\|$，有限维单位球紧性保证在某个单位向量 $f$ 上取到。在严格凸的 $\ell^p$ 中，三个单位向量之和达到范数三时三者必须相同。因此 $f=L_af=-L_{a^2}f$，其中 $L_a$ 表示左平移。但 $L_af=f$ 已给 $L_{a^2}f=f$，矛盾。故范数严格小于三，对所有 $1<p<\infty$ 成立。

---
