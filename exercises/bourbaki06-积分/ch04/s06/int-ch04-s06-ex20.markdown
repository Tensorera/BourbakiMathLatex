## 题面

**a)** 设 Y 是度量空间；对每个 $y \in Y$ 与每个 $r > 0$，用 B(y;r) 表示 Y 中以 y 为中心、以 r 为半径的开球。设 $\mathfrak{S}$ 是 Y 中一族开球，其直径在 R 中组成有界集，且使得对任一两两不相交球的序列 (B(yn;r\_n))（诸球属于 $\mathfrak{S}$），有 $\lim_{n \to \infty} r_n = 0$。证明：若 M 是诸球 B $\in \mathfrak{S}$ 的并，则存在两两不相交的球 B(yn;r\_n) $\in \mathfrak{S}$ 的一个序列，使得诸球 B(yn;4r\_n) 构成 M 的一个覆盖。（若 k > 0 是诸球 B $\in \mathfrak{S}$ 的半径之集的一个上界，则对 h 用归纳法定义球族 ( $\mathfrak{F}_h$ ) 的序列：球 B(yhj;r\_hj) $\in \mathfrak{S}$，使得 $\mathfrak{F}_h$ 在属于 $\mathfrak{S}$、两两不相交且与属于诸族 $\mathfrak{F}_i$（$i < h$）的球不相交、半径介于 $(2/3)^{h+1}k$ 与 $(2/3)^h k$ 之间的（有限）球族中是极大的。）

**b)** 设 X 是可度量化局部紧空间，d 是 X 上与其拓扑相容的度量；仍用 $\mathrm{B}(x;r)$ 表示关于该度量以 x 为中心、以 r > 0 为半径的开球，并用 $\delta(\mathrm{A})$ 表示 X 的子集 A 关于度量 d 的直径。设 $\mu$ 是 X 上满足下列条件的正测度：$1^{\circ}$ 每个开球都是 $\mu$ -可积的；$2^{\circ}$ $\mu(\mathrm{B}(x;4r)) \leqslant \mathrm{K} \cdot \mu(\mathrm{B}(x;r))$，其中 K 是与 x 和 r 无关的常数 > 1；$3^{\circ}$ 若开球序列 $(\mathrm{B}_{n})$ 使得 $\lim_{n \to \infty} \mu(\mathrm{B}_{n}) = 0$，则 $\lim_{n \to \infty} \delta(\mathrm{B}_{n}) = 0$；$4^{\circ}$ 若开球序列 $(\mathrm{B}_{n})$ 使得 $\lim_{n \to \infty} \delta(\mathrm{B}_{n}) = +\infty$，则 $\lim_{n \to \infty} \mu(\mathrm{B}_{n}) = +\infty$。

设 $f \in \mathcal{L}^p(X; \mu)$ 是取值 $\geqslant 0$ 的函数（$1 < p < +\infty$）；对每个 $x \in X$，令

$$
\overline {{{{f}}}} (x) = \sup \frac {1}{\mu (\mathrm{B})} \int_ {\mathrm{B}} f (y) d \mu (y),
$$

其中 B 跑遍以 $x$ 为中心的开球组成的集。证明 $\overline{f}$ 在 $X$ 上有限且下半连续。

**c)** 设 $f^*$ 是 $f$ 的递减重排（§5 习题 29）；对 $t > 0$，令

$$
\beta_ {f} (t) = \frac {1}{t} \int_ {0} ^ {t} f ^ {*} (s) d s,
$$

它是递减连续函数，满足 $f^* \leqslant \beta_f$；有 $\beta_f(t) = o(t^{-1/p})$（当 $t$ 趋于 0 或 $+\infty$ 时）（习题 19 a)）。最后，用 $\gamma_f$ 表示 $\beta_f$ 的逆函数，它定义在区间 $]0, \beta_f(0+)[$ 上，且当 $\beta_f(0+)$ 有限时以 0 延拓到该区间之外。

对每个 $t > 0$，用 $\mathrm{M}_t$ 表示 $x \in X$ 中使 $\overline{f}(x) > t$ 者组成的集。证明 $\mu(\mathrm{M}_t) \leqslant \mathrm{K} \cdot \gamma_f(t)$。（对每个 $x \in \mathrm{M}_t$，设 $\mathrm{B}_x$ 是以 $x$ 为中心的开球，使得 $\int_{\mathrm{B}_x} f(y) d\mu(y) \geqslant t \cdot \mu(\mathrm{B}_x)$；对球族 $\mathrm{B}_x$ 应用 a)。）

$d$ ) 由 $c$ ) 推出

$$
\int \left(\overline {{f}} (x)\right) ^ {p} d \mu (x) \leqslant \mathrm{K} \left(\frac {p}{p - 1}\right) ^ {p} \int \left(f (x)\right) ^ {p} d \mu (x).
$$

（注意第一项也可写成 $\int_0^{+\infty}pt^{p - 1}\big(\mu (\mathrm{M}_t)\big)dt$，并利用 Hardy 不等式（习题 19）。）

## 解答

**a)** 先按半径有上界 $k$ 来论证。在每一层 $\big((2/3)^{h+1}k,(2/3)^hk\big]$，选取与较早层的所选球不交、相互也不交的极大子族。可逐个加入可选的球而在有限步后停止，否则产生半径不趋于零的两两不交序列。任何未选球 $B(y;r)$ 必与某个半径 $s\ge2r/3$ 的已选球 $B(z;s)$ 相交，因而 $B(y;r)\subset B(z;4s)$，因为其中每个点到 $z$ 的距离小于 $2r+s\le4s$。这就给出所求可数覆盖。

若半径无上界，而所有球的直径至多 $D$，在半径至少 $1$ 的球中取极大不交子族，仍由假设它有限。某个所选球与一列半径趋于无穷的球相交，其中心 $z$ 到这些球的中心距离至多 $2D$。给定 $y\in Y$，这些半径充分大时它们包含 $y$，于是 $d(y,z)\le3D$。故 $Y$ 有界，半径足够大的一个原球便已覆盖 $Y$。这完成了只假设直径有界时的论证。

**b)** 题称“处处有限”错误：在 $\mathbf R$ 上取 Lebesgue 测度及 $f(x)=|x|^{-a}\mathbf1_{\{0<|x|<1\}}$，其中 $0<a<1/p$，则四项测度假设均成立，$f\in L^p$，但以 $0$ 为中心的半径 $r<1$ 的平均为 $r^{-a}/(1-a)$，故 $\overline f(0)=\infty$。下面证明扩充实值的下半连续性及 d) 的几乎处处有限性。每个球有有限质量；若某球质量为零，倍增性推出同中心所有球质量为零，则 $3^\circ$ 迫使这些球直径为零。所以除零测度的单点这一使定义无意义的退化情形外，球都有正质量。

若 $\overline f(x)>t$，可取半径 $r$ 使平均严格大于 $t$。将半径从下方逼近 $r$，仍有这样的半径，且可选 $\mu(\{y:d(x,y)=r\})=0$，因为有限质量的较大球内只有至多可数个正质量球面。当 $d(x,x')<\varepsilon$ 时，
$$
B(x;r-\varepsilon)\subset B(x';r)\subset B(x;r+\varepsilon).
$$
由球面为零和局部球内 $f$ 可积，夹在其中的球的质量和 $f$ 积分分别趋于 $B(x;r)$ 的相应值。因此 $\overline f>t$ 在 $x$ 的某邻域成立，给出下半连续性。

**c)** $\beta_f$ 递减、连续且 $f^*\le\beta_f$，因为它是递减函数在初始区间上的平均。等可测性给出 $N_p(f^*)=N_p(f)$，故习题 19(a) 给出两端的 $o(t^{-1/p})$。若 $\beta_f$ 在不同正参数处取同一值，则下降的 $f^*$ 几乎处处在到较大参数为止的整个初始区间等于那个值，故此值只能是 $\beta_f(0+)$. 因而题给逆函数可统一写为 $\gamma_f(t)=|\{s>0:\beta_f(s)>t\}|$，也包括 $f=0$ 的情形。

每个 $x\in M_t$ 选一球 $B_x$ 使 $\int_{B_x} f>t\mu(B_x)$。对任一有限不交子族，令 $U$ 为各球的并，由 Hölder 有
$$
t\mu(U)<\int_U f\le\|f\|_p\mu(U)^{1-1/p}.
$$
所以各球的质量有共同上界，$4^\circ$ 给出共同的直径上界；而在不交序列中质量必趋于零，$3^\circ$ 蕴含直径也趋于零。应用 a) 前可换用较小的半径表示同一球，使直径非零的球的半径至多两倍直径。具体取原半径和两倍直径的较小者；若后者较小，它仍大于球内点至中心的所有距离。对直径为零的球进一步缩小半径至多为其质量。这样不交序列的半径确实趋零。由 a) 取得不交的 $B_i$，其四倍球覆盖 $M_t$。若其并 $U$ 的质量为 $m>0$，则 $m<\infty$ 且
$$
tm<\int_U f\,d\mu\le\int_0^m f^*(s)\,ds .
$$
末项上界由上水平集积分得到：$\mu(U\cap\{f>v\})\le\min(m,D_f(v))$，右边恰是 $f^*$ 在 $]0,m[$ 的上水平集测度。故 $\beta_f(m)>t$，从而 $m\le\gamma_f(t)$。再由倍增性，$\mu(M_t)\le\sum_i\mu(4B_i)\le Km\le K\gamma_f(t)$；若没有所选球则结论直接成立。

**d)** 对 $\overline f$ 的 $p$ 次幂按上水平集积分，由 c) 得
$$
\int \overline f^{\,p}\,d\mu
\le K\int_0^\infty pt^{p-1}\gamma_f(t)\,dt
=K\int_0^\infty\beta_f(s)^p\,ds.
$$
最后应用习题 19(b) 于 $f^*$，并用等可测性，得到所求上界 $K(p/(p-1))^p\int f^p\,d\mu$。特别地 $\overline f$ 几乎处处有限。

---
