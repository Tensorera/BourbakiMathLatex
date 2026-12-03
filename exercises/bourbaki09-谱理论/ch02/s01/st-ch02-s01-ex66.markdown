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

我们用 $e\colon \mathbf{T}\to \mathbf{C}^{*}$ 表示由特征标 $x\mapsto e^{2i\pi x}$（$\mathbf{R}$ 的特征标）过渡到商而定义的特征标。

设 $d \geqslant 2$ 为整数。设 $\alpha \in R$，并设 $g \in R[X]$ 为一个次数 < d 的多项式。设 a 与 q 为互素的整数，其中 $q \neq 0$，使得

$$
\left| \alpha - \frac {a}{q} \right| \leqslant \frac {1}{q ^ {2}}.
$$

**a)** 设 $\alpha \notin \mathbf{Z}$。设 N 与 M 为满足 $\mathrm{M} \geqslant 0$ 的整数。我们有

$$
\Big | \sum_ {n = N} ^ {N + M} e ^ {2 i \pi \alpha n} \Big | \leqslant \frac {1}{| \sin (\pi \alpha) |}.
$$

**b)** 我们记 $D = 2^{d-1}$。对每个 $\varepsilon > 0$，存在实数 $C(\varepsilon, d) \geqslant 0$，使得对每个整数 $P \geqslant 1$，有

$$
\left| \sum_ {n = 1} ^ {\mathrm{P}} e ^ {2 i \pi (\alpha n ^ {d} + g (n))} \right| \leqslant \mathrm{C} (\varepsilon , d) \mathrm{P} ^ {1 + \varepsilon} \left(\mathrm{P} ^ {- 1 / \mathrm{D}} + q ^ {- 1 / \mathrm{D}} + \left(\frac {\mathrm{P} ^ {d}}{q}\right) ^ {- 1 / \mathrm{D}}\right).
$$

（对 d 用归纳法，把不等式左端的平方化为次数 $\leqslant d - 1$ 的一族多项式；当 d = 2 时，应用 a)。可以证明并利用估计式

$$
d (n) = \mathrm{O} (n ^ {\varepsilon})
$$

（当 $n \to +\infty$），其中 $n \geqslant 1$，$d(n)$ 是 n 在 N 中的因子的个数，且此式对每个实数 $\varepsilon > 0$ 都成立。

**c)** 由此给出练习 35 的 c) 中断言的一个新证明。

## 解答

以 $e(t)=e^{2\pi it}$ 记相位，$\|t\|$ 表示到最近整数的距离。在 b) 中可将 $(a,q)$ 同时换号，故取 $q>0$；题面负分母时各项应使用 $|q|$。

**a)** 等比和的模至多 $2/|1-e(\alpha)|=1/|\sin(\pi\alpha)|$。

**b)** 设 $F(X)=\alpha X^d+g(X)$，$S=\sum_{1\le n\le P}e(F(n))$。写 $\Delta_hF(n)=F(n+h)-F(n)$。迭代差分给出对 $1\le j\le d-1$ 的估计
$$
|S|^{2^j}\ll_d P^{2^j-j-1}
\sum_{|h_1|,\ldots,|h_j|<P}
\left|\sum_{n\in I_{\mathbf h}}e\big(\Delta_{h_j}\cdots\Delta_{h_1} F(n)\big)\right|,
$$
其中 $I_{\mathbf h}$ 是所有 $n+\sum_{i\in J}h_i$ 都在 $[1,P]$ 的整数区间。$j=1$ 由展开平方并按两指标之差分组。归纳时对右端平方，用 Cauchy–Schwarz 拉出至多 $(2P)^j$ 个位移组，再展开每个内和的平方并按新位移 $h_{j+1}$ 分组，外部幂次变成 $2^{j+1}-(j+1)-1$。

取 $j=d-1$、$D=2^{d-1}$。任何 $h_i=0$ 的贡献至多 $O_d(P^{d-1})$。其余差分多项式的线性系数是 $d!\alpha h_1\cdots h_{d-1}$；由 a) 内和至多 $\min(P,C/\|\alpha d!h_1\cdots h_{d-1}\|)$，约定零距离的倒数为 $+\infty$。对任意 $\eta>0$，整数 $u\ge1$ 的约数数目满足 $d(u)\ll_\eta u^\eta$。确实，写 $u=\prod_p p^{a_p}$；对充分大的 $p$ 有 $a+1\le2^a\le p^{\eta a}$，对其余有限个 $p$，$(a+1)p^{-\eta a}$ 的上确界有限。故固定 $u=d!|h_1\cdots h_{d-1}|$ 的位移数组个数至多 $2^{d-1}d(u)^{d-1}$，可对任意 $\eta>0$ 吸收入 $O_{d,\eta}(P^\eta)$。

在任一长度至多 $q$ 的整数块 $u_0+r$（$0\le r<q$）上，$\alpha(u_0+r)$ 与 $\alpha u_0+ar/q$ 在圆周上的距离不超过 $1/q$，而后者按 $1/q$ 等距。故在每个以 $1/q$ 为步长的距离范围中至多有绝对常数个 $\|\alpha u\|$，最靠近 $0$ 的范围贡献 $O(P)$，其余贡献 $O(q\log(2q))$。于是
$$
|S|^D\ll_{d,\eta}P^{D-d+\eta}
\left[P^{d-1}+
 \left(\frac{P^{d-1}}q+1\right)\big(P+q\log(2q)\big)\right].
$$
若 $q>P^d$，题面右端由 $(q/P^d)^{1/D}$ 已控制平凡界 $P$。否则 $\log(2q)\ll_{d,\eta}P^\eta$，且 $P^{1-d}\le P^{-1}$。整理得 $|S|^D\ll_{d,\eta}P^{D+2\eta}(P^{-1}+q^{-1}+q/P^d)$。取 $D$ 次根并令 $2\eta/D\le\varepsilon$ 即得。

**c)** 对习题 35 c) 的多项式 $P_0$ 及非零整数频率 $m$，首项系数 $\beta$ 仍无理。一阶由 a) 直接可证。若次数 $d\ge2$，取 $\beta$ 的既约逼近 $a/q$（$|\beta-a/q|\le q^{-2}$），其中 $q$ 可任意大。把前 $N$ 项按每 $q$ 项分块。平移 $mP_0$ 的变量只改动低阶系数，故 b) 对每整块一致给出归一化和 $O_{d,\varepsilon}(q^{-1/D+\varepsilon})$，尾块至多 $q$ 项。令 $N\to\infty$ 后再沿逼近使 $q\to\infty$，取 $\varepsilon<1/D$，Weyl 判据给出模 $1$ 一致分布。

---
