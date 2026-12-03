## 题面

除非另有说明，以下的希尔伯特空间均假定为复空间。

我们沿用上一习题的记号；特别地，我们考虑实数序列 $\boldsymbol{\mu} = (\mu_n)_{n\in \mathbf{N}}$ ，它满足条件 (24) 且使半双线性形式 $b_{\mu}$ 分离。我们把 $\mathbf{C}[\mathrm{X}]$ 与 $\mathrm{E}_{\mu}$ 的一个稠密子空间等同起来。

**a)** 存在唯一的多项式序列 $(p_{n})_{n\in\mathbf{N}}$ （属于 C[X]），使下列条件得到满足（“与 $\mu$ 相关联的第一类正交多项式”）：

**(i)** 族 $(p_n)$ 是 $\mathrm{E}_{\mu}$ 的标准正交基；

**(ii)** 多项式 $p_n$ 的次数为 $n$ （对所有 $n \in \mathbf{N}$ ）；

**(iii)** $\mathrm{X}^n$ 在 $p_n$ 中的系数属于 $\mathbf{R}_+^*$ 。

此外，我们有 $p_n \in \mathbf{R}[\mathbf{X}]$ （对所有 $n \in \mathbf{N}$ ），且 $p_0 = 1 / \sqrt{\mu_0}$ 。我们还记 $p_{-1} = 0$ 。

**b)** 存在序列 $(a_{n})_{n\geqslant -1}$ （在 $\mathbf{R}_{+}^{*}$ 中）与序列 $(b_{n})_{n\in \mathbf{N}}$ （在 $\mathbf{R}$ 中），使 $a_{-1} = 1$ 且

$$
u _ {\pmb {\mu}} (p _ {n}) = a _ {n} p _ {n + 1} + b _ {n} p _ {n} + a _ {n - 1} p _ {n - 1}
$$

对所有 $n \in \mathbf{N}$ 成立。这些序列是唯一的。

**c)** 对每个 $n \geqslant 1$ ，$X^{n}$ 在正交多项式 $p_{n}$ 中的系数等于 $(a_{0} \cdots a_{n-1})^{-1}$ 。

**d)** 设 $\mathcal{F}$ 为由复数序列 $(z_{n})_{n\geqslant -1}$ （满足 $z_{-1} = 0$ ）组成的复向量空间。我们用 $\widetilde{v}_{\mu}$ 表示从 $\mathcal{F}$ 到其自身的线性映射，它满足 $\widetilde{v}_{\mu}(z_n) = (w_n)_{n\in \mathbf{N}}$ ，其中 $w_{-1} = 0$ 且

$$
w _ {n} = a _ {n} z _ {n + 1} + b _ {n} z _ {n} + a _ {n - 1} z _ {n - 1}
$$

对所有 $n \in N$ 成立。

对每个 $s \in \mathbf{C}$ ，序列 $z_s = (p_n(s))_{n \geqslant -1}$ 是 $\mathcal{F}$ 中唯一的满足 $(z_s)_0 = p_0(z)$ 且 $\widetilde{v}_{\boldsymbol{\mu}}(z_s) = sz_s$ 的序列。

**e)** 设 $z$ 与 $w$ 为 $\mathcal{F}$ 的元素。我们通过令下式成立来定义序列 $\mathrm{W}(z,w) = (\mathrm{W}_n(z,w))_{n\in \mathbf{N}}$ ：

$$
\mathrm{W} _ {n} (z, w) = a _ {n} (z _ {n + 1} w _ {n} - z _ {n} w _ {n + 1})
$$

对 $n\in \mathbf{N}$ 成立。我们有

$$
\mathrm{W} _ {n} (z, w) = \sum_ {j = 0} ^ {n} (\widetilde {v} _ {\boldsymbol {\mu}} (z) _ {j} w _ {j} - z _ {j} \widetilde {v} _ {\boldsymbol {\mu}} (w) _ {j})
$$

对所有 $n \in N$ 成立。

$f)$ 设 $\mathrm{P} \subset \ell^2(\mathbf{N})$ 为具有有限支撑的序列组成的空间。对每个 $z \in \mathrm{P}$ ，序列 $\widetilde{v}_{\boldsymbol{\mu}}(z)$ 属于 $\ell^2(\mathbf{N})$ 。

我们用 $v_{\mu}$ 表示 $\ell^2(\mathbf{N})$ 上以 P 为定义域、由 $z \mapsto \widetilde{v}_{\mu}(z)$ 给出的部分算子。它是对称的。

**g)** $v_{\mu}$ 的伴随是部分算子，其定义域为

$$
\mathrm{dom} (v _ {\boldsymbol {\mu}} ^ {*}) = \{z \in \ell^ {2} (\mathbf {N}) | \widetilde {v} _ {\boldsymbol {\mu}} (z) \in \ell^ {2} (\mathbf {N}) \}
$$

且满足 $v_{\mu}^{*}(z) = \widetilde{v}_{\mu}(z)$ （对 $z \in \mathrm{dom}(v_{\mu}^{*})$ ）。

$h)$ 对所有 $z$ 与 $w$ （属于 $\mathrm{dom}(v_{\mu}^{*})$ ），$\mathrm{W}_{n}(\overline{z}, w)$ 当 $n \to +\infty$ 时的极限存在，且等于 $\langle w | v_{\mu}^{*}(z) \rangle - \langle v_{\mu}^{*}(w) | z \rangle$ 。

**i)** 设 $s \in C$ 。$v_{\boldsymbol{\mu}}^{*} - s \cdot 1_{\ell^{2}(\mathbf{N})}$ 的核维数 $\leqslant 1$ ；其维数为 1 当且仅当 $z_{s} \in \ell^{2}(\mathbf{N})$ ，且此时它由 $z_{s}$ 生成。

**j)** 部分算子 $v_{\mu}$ （相应地 $u_{\mu}$ ）的闭包的亏指标为 (0, 0) 或 (1, 1)；第一种情形成立当且仅当存在 $s \in \mathbf{C} - \mathbf{R}$ 使 $z_s \notin \ell^2(\mathbf{N})$ 。（对 $u_{\mu}$ 的情形，注意映射 $X^n \mapsto e_n$ （其中 $(e_n)$ 是 $\ell^2(\mathbf{N})$ 的典范基）诱导出 $E_{\mu}$ 到 $\ell^2(\mathbf{N})$ 的一个等距同构，使我们可以把 $u_{\mu}$ 与 $v_{\mu}$ 等同起来。）

$k)$ 设 $s \in \mathbf{C}$ ，$f \in \mathrm{Ker}(u_{\mu}^{*} - s \cdot 1_{\mathrm{E}_{\mu}})$ 。若 $\langle f | 1 \rangle = 0$ ，则 $f = 0$ 。

**l)** 设 $u_1$ 与 $u_2$ 为 $u_\mu$ 在 $\mathrm{E}_\mu$ 上的两个自伴扩张。我们有 $u_1 = u_2$ ，当且仅当存在 $s \in \mathbf{C} - \mathbf{R}$ 使 $\langle \mathrm{R}(u_1, s)1|1\rangle = \langle \mathrm{R}(u_2, s)1|1\rangle$ 。（假设这样一个等式成立；令 $f_1 = \mathrm{R}(u_1, s)1$ ，并证明 $f_1$ 不属于 $\overline{u}_\mu$ 的定义域；由此推出 $u_1$ 与 $u_1$ 到 $\mathrm{dom}(\overline{u}_\mu) \oplus \mathbf{C}f_1$ 的限制的闭包重合。对 $u_2$ 与 $f_2 = \mathrm{R}(u_2, s)1$ 作同样的推理，然后证明 $f_1 = f_2$ ，从而得出 $u_1 = u_2$ 。） m) 假设 $u_\mu$ 不是本质自伴的。则至少存在两个测度 $\nu \in \mathcal{M}_{\mathrm{m}}(\mathbf{R})$ （满足 $\nu(x^n) = \mu_n$ ，对所有 $n \in \mathbf{N}$ ）。 n) 以下设 $u_\mu$ 本质自伴。对每个 $s \in \mathbf{C} - \mathbf{R}$ ，存在多项式序列 $(r_{s,m})_{m \in \mathbf{N}}$ ，使 $(x - s)r_{s,m}$ 在 $\mathrm{E}_\mu$ 中当 $m \to +\infty$ 时收敛于常函数 1。

**m)** 设 $\nu\in\mathcal{M}_{\mathrm{m}}(\mathbf{R})$ 为满足 $\nu(x^{n})=\mu_{n}$ （对所有 $n\in\mathbf{N}$ ）的测度。对每个 $m\in\mathbf{N}$ ，不等式

$$
\left| \int_ {\mathbf {R}} \frac {d \nu (t)}{t - s} - \int_ {\mathbf {R}} r _ {s, m} (t) d \nu (t) \right| \leqslant \frac {\mu_ {0} ^ {2}}{| \mathcal {I} (s) ^ {2} |} \| 1 - (x - s) r _ {s, m} \| _ {\mathrm{E} _ {\mu}}
$$

成立。

**p)** 测度 $\nu$ 是唯一的。

## 解答

内积取第一变元共轭线性，并依本书取 $R(v,s)=(s-v)^{-1}$。

**(a)** 对 $1,X,X^2,\ldots$ 逐次作 Gram–Schmidt 正交化，并把每个剩余项除以其正范数。分离性使剩余项均非零，且它们首项系数为正，故得到所需的正交多项式。每个有限初段与相应单项式初段张成相同子空间，故这族向量稠密。次数至多 $n$ 的子空间中，前一初段的正交补为一维，单位长度和正首项系数给出唯一性。因各内积矩 $\mu_n$ 为实数，所有系数为实数，且 $p_0=\mu_0^{-1/2}$。

**(b, c)** 因 $Xp_n$ 的次数为 $n+1$，其展开只含 $p_0,\ldots,p_{n+1}$。乘 $X$ 对称，因此对 $j\le n-2$，$\langle p_j,Xp_n\rangle=\langle Xp_j,p_n\rangle=0$。若 $c_n$ 为 $p_n$ 的首项系数，则比较首项得 $a_n=c_n/c_{n+1}>0$。由对称性，$p_{n-1}$ 的系数为 $a_{n-1}$，而 $b_n=\langle p_n,Xp_n\rangle$ 实。正交基展开给出唯一性，$a_{-1}=1$ 是已定约定。故准确的首项系数为 $c_n=\mu_0^{-1/2}(a_0\cdots a_{n-1})^{-1}$。题面 (c) 的公式在 $\mu_0=1$ 时成立。

**(d)** 将 (b) 在 $X=s$ 取值，即得三项递推。由 $z_{-1}=0$、$z_0=p_0$，以及每个 $a_n\ne0$，递推唯一决定所有 $z_{n+1}$；此处题面的 $p_0(z)$ 即常数 $p_0$。

**(e)** 直接代入，求和式的第 $j$ 项等于 $W_j(z,w)-W_{j-1}(z,w)$，约定 $W_{-1}=0$。求和即得公式。

**(f, g)** 有限支撑的序列经三对角矩阵作用仍为有限支撑，矩阵实对称故 $v_\mu$ 对称。若 $z$ 在伴随定义域，对标准基 $e_j$ 测试伴随关系，就得到 $(v_\mu^*z)_j=(\widetilde v_\mu z)_j$，故右侧必须平方可和。反之若右侧平方可和，逐个标准基的等式可线性延伸到所有有限支撑序列，恰是伴随定义域的判据。

**(h)** 将 (e) 用于 $\bar z,w$。两项级数因 Cauchy–Schwarz 都绝对收敛，其和为 $\langle v_\mu^* z,w\rangle-\langle z,v_\mu^*w\rangle$。它是题面右端 $\langle w,v_\mu^*z\rangle-\langle v_\mu^*w,z\rangle$ 的共轭。若要得到题面右端，则左端应为 $W_n(z,\bar w)$。这一共轭位置可由有限和直接核对。

**(i, j)** 伴随齐次方程按 (d) 的递推，所有形式解构成由 $z_s$ 张成的直线。一个形式解在 $\ell^2$ 中时，其三对角作用等于自身的标量倍，故属于伴随定义域。于是所述核维数结论成立。令 $U p_n=e_n$，这才是把 $u_\mu$ 化为 $v_\mu$ 的酉同构，题面的 $X^n\mapsto e_n$ 一般不等距。亏空间的维数在上下各半平面内分别恒定，共轭把两者互换，故亏指标为 $(0,0)$ 或 $(1,1)$，且第一种恰当某一非实 $s$ 的 $z_s$ 不在 $\ell^2$ 中。

**(k)** 在 $U$ 下，常数 $1$ 映到 $\sqrt{\mu_0}e_0$。一个伴随特征向量若第零坐标为零，则由递推逐项为零。

**(l)** 反向显然。假定给出了所述等式，记 $f_i=R(u_i,s)1$。则 $f_1-f_2\in\ker(u_\mu^*-s)$，且依假定与 $1$ 正交，故由 (k) 为零。也可由此直接比较全部预解算子：对任一多项式 $p$，写 $p(X)=p(s)+(X-s)q(X)$，于是两预解算子在 $p$ 上都取值 $p(s)f_1-q$，从稠密性得它们相同。为说明题示的图定义域论证，若闭包 $T=\bar u_\mu$ 已自伴，两个扩张当然重合；否则其亏指标为 $(1,1)$。此时 $1$ 不在 $\operatorname{im}(s-T)$ 内，该像与 $\ker(\bar s-T^*)$ 正交，而 (k) 表明 $1$ 与此非零亏空间不正交。故 $f_i\notin\operatorname{dom}T$，且自伴扩张定义域模 $\operatorname{dom}T$ 恰一维，于是 $\operatorname{dom}u_i=\operatorname{dom}T+\mathbb C f_i$，也给出结论。

**(m)** 非本质自伴时，亏指标 $(1,1)$ 给出至少两个不同自伴扩张。各扩张关于 $1$ 的谱测度有全部矩，因为每次施加扩张于多项式都等于乘 $X$，特别是 $\langle1,u_i^n1\rangle=\mu_n$。若两测度相同，则它们给出相同的预解矩阵元，因 (l) 两扩张须相同，矛盾。

**(n)** 若 $T$ 自伴，$X-s$ 作用于多项式的像稠密。确实，$T-s$ 满射，且多项式按定义是 $T$ 的图范数核心。用多项式逼近 $(T-s)^{-1}1$ 即得结论。

**(o, p)** 把重复编号的最后一个 **m)** 理解为 **o)**。在每个矩测度下，任一多项式的 $L^2(\nu)$ 范数等于其 $E_\mu$ 范数。对 Cauchy 变换与多项式积分之差，Cauchy–Schwarz 给出准确的统一估计
$$
\left|\int (t-s)^{-1}\,d\nu(t)-\int r_{s,m}(t)\,d\nu(t)\right|
\le \frac{\sqrt{\mu_0}}{|\operatorname{Im}s|}
\bigl\|1-(X-s)r_{s,m}\bigr\|_{E_\mu}.
$$
题面排印的常数一般不成立。例如取 $\mu_0=1$、支撑在 $[-1,1]$ 的均匀概率测度、$s=2i$ 和 $r_{s,0}=0$，则左端至少为 $2/5$，右端按题面只有 $1/4$。由 (n)，Cauchy 变换等于 $\lim_m\int r_{s,m}\,d\nu$，后者仅由矩决定。两个有限正测度若 Cauchy 变换相同，则它们与每个 Poisson 核的卷积相同。让核的尺度趋于零，对任意连续紧支撑函数积分，得到两测度相同。

---
