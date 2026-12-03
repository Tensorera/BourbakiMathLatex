## 题面

我们记 $G = R_{+}^{*}$ ；它是一个局部紧交换群，且测度 $\mu = dx/x$ 是 G 上的哈尔测度。群 G 与群 iR 通过映射 $(x, it) \mapsto x^{it}$ 处于对偶；$\mu$ 的对偶测度是 iR 上的勒贝格测度（参见 II, p. 236 的推论 4）。我们用 F 表示 G 的傅里叶变换，用 $\overline{F}$ 表示 $\widehat{G}$ 的傅里叶余变换。

我们用 X 表示 G 上的恒等函数。

**a)** 设 $\nu$ 为 G 上的正测度。我们用 $\mathrm{I}_{\nu}$ 表示这样的 $\sigma \in \mathbf{R}$ 所成的集合：函数 $\mathrm{X}^{\sigma}$ 是 $\nu$ -可积的；用 $\mathrm{B}_{\nu}$ 表示这样的 $s \in \mathbf{R}$ 所成的集合：$\mathcal{R}(s) \in \mathrm{I}_{\nu}$ 。集合 $\mathrm{I}_{\nu}$ 是 $\mathbf{R}$ 的一个区间，而函数 $s \mapsto \nu(\mathrm{X}^s)$ 在 $\mathrm{B}_{\nu}$ 的内部有定义且全纯。

**b)** 设 $f$ 为 G 上的局部可积函数。我们记 $\mathrm{I}_{f} = \mathrm{I}_{f\cdot \mu}$ 与 $\mathrm{B}_f = \mathrm{B}_{f\cdot \mu}$ 。对每个 $s \in \mathrm{B}_f$ ，我们令

$$
\widehat {f} (s) = \int_ {\mathrm{G}} f (x) x ^ {s} d \mu (x).
$$

若存在 $\delta > 0$ 与 $c \geqslant 0$ ，使得 $|\widehat{f}(s)| \leqslant c(1 + |s|)^{-1 - \delta}$ 对 $s \in \mathrm{B}_f$ 成立，则对所有 $\sigma$ （属于 $\mathrm{B}_f$ 的内部），我们有

$$
f (x) = \frac {1}{2 \pi} \int_ {\mathbf {R}} \widehat {f} (\sigma + i t) x ^ {- \sigma - i t} d t.
$$

**c)** 设 $f \in \mathcal{L}^{2}(\mathrm{G})$ 。假设 0 属于 $I_{f}$ 的内部。则我们有 $\overline{\mathcal{F}} f(it) = \widehat{f}(it)$ 对几乎所有 $t \in \mathbf{R}$ 成立。

**d)** 设 $f$ 与 $g$ 为 $\mathbf{G}$ 上的可测函数。设 $\sigma$ 为实数，使得 $\mathrm{X}^{-2\sigma}f\in \mathrm{L}^2 (\mathrm{G})$ 且 $\mathrm{X}^{2\sigma}g\in \mathrm{L}^2 (\mathrm{G})$ 。则我们有

$$
\int_ {\mathrm{G}} f g d \mu = \frac {1}{2 \pi} \int_ {\mathbf {R}} \widehat {f} (- \sigma - i t) \widehat {g} (\sigma + i t) d t.
$$

**e)** 设 $f$ 与 $g$ 为 $G$ 上的可测函数。假设

**(i)** 存在 $c \in \mathbf{R}$ ，使得 $|f(x)| \leqslant cx / (1 + x)$ 对所有 $x \in \mathbf{G}$ 成立；

**(ii)** 有 ]0,1[ ⊂ I $_{g}$ ，且对每个满足 0 < σ < 1 的 σ，函数 X $^{\sigma}$ g 有界；

**(iii)** 存在 $c' \in \mathbf{R}$ ，使得 $|\widehat{g}(s)| \leqslant c'(1 + |s|)^{-2}$ 对所有 $s \in \mathbf{C}$ （满足 $\mathcal{R}(s) \in ]0, 1[$ ）成立。

则我们有

$$
\int_ {\mathrm{G}} f g d \mu = \frac {1}{2 \pi} \int_ {\mathbf {R}} \widehat {f} (- \sigma - i t) \widehat {g} (\sigma + i t) d t
$$

对所有 $\sigma\in\mathbf{R}$ （满足 $0<\sigma<1$ ）成立。

**f)** 设 $\sigma \in \mathbf{R}$ ，$f \in \mathcal{C}(\sigma + i\mathbf{R})$ 。G 上存在正测度 $\nu$ ，使得 $\sigma \in \mathrm{I}_{\nu}$ 且 $\widehat{\nu}(\sigma + it) = f(\sigma + it)$ 对所有 $t \in \mathbf{R}$ 成立，当且仅当对每个整数 $n \geqslant 1$ 、复数的每个族 $(t_i)_{0 \leqslant i \leqslant n}$ 与任意族 $(z_i)_{0 \leqslant i \leqslant n}$ （$\mathcal{R}(z_i) = \sigma$ 对所有 $i$ ），我们有

$$
\sum_ {i = 0} ^ {n} \sum_ {j = 0} ^ {n} \bar {t} _ {i} t _ {j} f \left(\frac {1}{2} (\overline {{z}} _ {i} + z _ {j})\right) \geqslant 0.
$$

## 解答

写 $x=e^u$，则 $d\mu=du$，并采用 $\int h(u)e^{itu}\,du$ 的正号变换。相对于该坐标 $t$ 的对偶 Haar 测度为 $dt/(2\pi)$，与题中反演式一致。

**(a)** $B_\nu$ 中的参数 $s$ 取复数。对 $I_\nu$ 中的两点应用 Hölder 不等式，得到它们之间每点也在 $I_\nu$。对平带内部的一紧子集，取 $\sigma_-,\sigma_+\in I_\nu$ 严格夹住所有实部。每个 $x^{\operatorname{Re}s}|\log x|^j$ 都可由 $C_j(x^{\sigma_-}+x^{\sigma_+})$ 一致控制。故积分在内部可按 $s$ 微分，得到全纯性。复值 $f$ 的 $I_f$ 按 $|f|\mu$ 的绝对可积性定义。

**(b)** 当 $\sigma\in\operatorname{int}I_f$ 时，令 $h_\sigma(u)=e^{\sigma u}f(e^u)$。它属于 $L^1$，其正号 Fourier 变换为 $\widehat f(\sigma+it)$。题给衰减使此变换属于 $L^1(dt)$。Fourier 反演给题式，对几乎所有 $x$ 成立，而右边给出连续代表；当原 $f$ 连续时即处处成立。

**(c)** 由 $0\in I_f$ 可知 $f\in L^1\cap L^2$。在此交空间上，Plancherel 余变换与通常正号积分相同，故在对数坐标下得到所求等式。

**(d)** 要在题中给定的直线 $\pm\sigma+i\mathbb R$ 上使用右式，正确的平方可积条件为 $X^{-\sigma}f,X^\sigma g\in L^2$，即 $\int x^{-2\sigma}|f(x)|^2\,d\mu$ 和 $\int x^{2\sigma}|g(x)|^2\,d\mu$ 有限。在此条件下，令 $h(u)=e^{-\sigma u}f(e^u)$、$k(u)=e^{\sigma u}g(e^u)$，对 $h,\bar k$ 使用 Plancherel 得
$$
\int h k\,du=\frac{1}{2\pi}\int \widehat h(-t)\widehat k(t)\,dt.
$$
在一般 $L^2$ 情形右端的变换取 Plancherel 意义，在相应权函数也属于 $L^1$ 时便是原积分。题中原平方可积条件只保证可在 $\pm2\sigma$ 直线上这样使用。例如 $\sigma>0$ 时取 $f(e^u)=e^{3\sigma u/2}1_{(0,\infty)}(u)$，$g$ 任取连续紧支集函数。题给条件成立，但 $\widehat f(-\sigma-it)$ 的积分不存在，对应权函数也不在 $L^2$。

**(e)** 对 $0<\sigma<1$，条件 (i) 使 $e^{-\sigma u}f(e^u)$ 在两端都受指数衰减控制，故属于 $L^1\cap L^2$。条件 (ii) 使 $e^{\sigma u}g(e^u)$ 既可积又有界，故也属于 $L^2$。应用 (d) 的等式，所得变换均为通常积分。条件 (iii) 还直接保证 $t$ 上的绝对可积性。

**(f)** 若 $\nu$ 存在，把有限正测度 $X^\sigma\nu$ 按 $x\mapsto\log x$ 推到 $\mathbb R$，其特征函数为 $t\mapsto f(\sigma+it)$，故后者正定。反之写 $z_j=\sigma+2iu_j$，题给不等式恰是 $t\mapsto f(\sigma+it)$ 的正定条件。由 Bochner 定理，它是某个有限正测度 $\eta$ 的特征函数。把 $\eta$ 按 $u\mapsto e^u$ 推到 $G$，再乘 $X^{-\sigma}$ 得正 Radon 测度 $\nu$，满足 $\sigma\in I_\nu$，且 Mellin 积分正是给定的 $f$。

---
