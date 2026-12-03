## 题面

在第 II 章的所有习题中，我们按照 II，第 236 页推论 3，把 $R^{n}$（相应地，$(\mathbf{R}/\mathbf{Z})^{n}$、$Z^{n}$）的对偶与 $R^{n}$（相应地，$Z^{n}$、$(\mathbf{R}/\mathbf{Z})^{n}$）等同。对 $R^{n}$ 中的 x 与 y，我们记 $x \cdot y = \sum_{i} x_{i} y_{i}$。我们置 T = R/Z，并给 T 赋以其实 Lie 群结构（LIE，III，第 105 页，命题 11）。我们常把函数 f 的 Fourier 变换记作 $\widehat{f}$。

对每个非零实数 t，我们记 $s(t) = t/|t|$，并置 $s(0) = 0$（符号函数）。

若 E 是一个拓扑向量空间，$(x_{h})_{h\in\mathbf{Z}}$ 是 E 的元素的一个族，我们称通项为 $x_{h}$ 的级数在 E 中对称收敛到 $x\in E$，如果序列 $(s_{n})_{n\geqslant1}$（由

$$
s _ {n} = \sum_ {- n \leqslant h \leqslant n} x _ {h}
$$

所定义）在 E 中收敛到 $x$。

局部紧拓扑空间 X 上的概率测度是总质量为 1 的正测度。我们用 $\mathcal{P}(\mathrm{X})$ 表示 X 上概率测度所成的集合。

除另有说明外，G 表示一个局部紧交换拓扑群。

我们沿用前一习题的记号。设 M 与 $N \geqslant 1$ 是整数，$(a_{n})_{\mathrm{M} < n \leqslant \mathrm{M} + \mathrm{N}}$ 是复数的一个族。设 $\delta > 0$ 是一个实数，$R \geqslant 1$ 是一个整数，$(\xi_{r})_{1 \leqslant r \leqslant \mathrm{R}}$ 是实数的一个族，满足 $\inf_{h \in \mathbf{Z}} |\xi_{r} - \xi_{r'} - h| \geqslant \delta$（对所有 $r \neq r'$）。

对每个 $x\in \mathbf{R}$，置

$$
\mathrm{S} (x) = \sum_ {n = \mathrm{M} + 1} ^ {\mathrm{M} + \mathrm{N}} a _ {n} e ^ {2 i \pi n x}.
$$

**a)** 我们有

$$
\sum_ {r = 1} ^ {\mathrm{R}} | \mathrm{S} (\xi_ {r}) | ^ {2} \leqslant (\mathrm{N} + \delta^ {- 1} - 1) \sum_ {n = \mathrm{M} + 1} ^ {\mathrm{M} + \mathrm{N}} | a _ {n} | ^ {2}
$$

（“大筛法不等式”）。

考察函数 $\tau\colon z\mapsto\sigma(\delta z)$，其中 $\sigma$ 是前一习题的问题 $f$) 与 $g$)（对区间 $[\alpha,\beta]=[ \delta(M+1),\delta(M+N)]$）中的函数；置

$$
\mathrm{S} ^ {*} (x) = \sum_ {n = \mathrm{M} + 1} ^ {\mathrm{M} + \mathrm{N}} a (n) \tau (n) ^ {- 1} e ^ {2 i \pi n x}
$$

并注意

$$
\mathrm{S} (x) = \int_ {- \delta / 2} ^ {\delta / 2} \widehat {\tau} (t) \mathrm{S} ^ {*} (t + x) d t.
$$

置 $x = \xi_r$，应用 Cauchy–Schwarz 不等式并对 $r$ 求和。）

**b)** 常数 $N + \delta^{-1} - 1$ 是最优的。

## 解答

**a)** 取 $0<\delta\le1$；若 $R\ge2$，分离条件自动推出 $\delta\le1/2$。$R=1$ 且任意 $\delta>1$ 是原式例外，取 $N=1$ 即反例。由习题 56，对题给 $\alpha,\beta$ 取 $\sigma$，并令 $\tau(x)=\sigma(\delta x)$。$N=1$ 的退化区间可取 $F(z)=k(z-\alpha)$，$\sigma(z)=\sin(\pi(z-\alpha))/(\pi(z-\alpha))$。于是
$$
|\tau(n)|\ge1\quad (M<n\le M+N),\quad
\|\widehat\tau\|_2^2=\|\tau\|_2^2=\delta^{-1}(\beta-\alpha+1)=N-1+\delta^{-1},
$$
且 $\widehat\tau$ 支集在 $I=[-\delta/2,\delta/2]$。令 $S^*$ 如题。反演给题中的表示，故
$$
|S(\xi_r)|^2\le \|\widehat\tau\|_2^2\int_I |S^*(\xi_r+t)|^2\,dt.
$$
各 $\xi_r+I$ 模 $1$ 除端点外互不相交，求和后积分至多 $\|S^*\|_{L^2(\mathbf T)}^2=\sum |a_n/\tau(n)|^2\le\sum|a_n|^2$。

**b)** 最优性是对所有参数统一的。取整数 $R\ge2$、$\delta=1/R$、$\xi_r=r/R$、$N=qR+1$，并只令 $n\equiv M+1\pmod R$ 的 $q+1$ 个系数为 $1$。每个取样值模为 $q+1$，所以所需常数至少 $R(q+1)=N-1+\delta^{-1}$。

---
