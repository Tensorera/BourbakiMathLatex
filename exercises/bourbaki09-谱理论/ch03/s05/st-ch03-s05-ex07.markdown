## 题面

在下面的习题中，当 E 是巴拿赫空间时，我们用 $\mathcal{C}alk(E)$ 表示卡尔金代数 $\mathcal{L}(E)/\mathcal{L}^{c}(E)$ 。用 $\pi$ 表示从 $\mathcal{L}(E)$ 到 $\mathcal{C}alk(E)$ 上的典范投影 。

若 E 是复希尔伯特空间，我们给 $\mathcal{C}alk(\mathrm{E})$ 赋以由 $\mathcal{L}(\mathrm{E})$ 的对合经取商而诱导的对合。

我们给单位圆 $S_{1} \subset \mathbf{C}$ 赋以规范化哈尔测度。设 E 是复希尔伯特空间 $\mathrm{L}^{2}(\mathbf{S}_{1})$ 。对 $n \in \mathbf{Z}$ ，设 $e_{n}$ 是 E 的元素 $z \mapsto z^{n}$ 。设 F ⊂ E 是由诸 $e_{n}$ （其中 $n \geqslant 0$ ）生成的闭子空间，并设 $p: E \to F$ 是正交投影。对 $f \in L^{\infty}(\mathbf{S}_{1})$ ，我们在 E（相应地，F）上定义线性映射 $M_{f}$（相应地，$T_{f}$）如下：$\mathrm{M}_{f}(g) = fg$ （$g \in E$ ），且 $T_{f} = p \circ M_{f}$ 。我们称 $T_{f}$ 为以 f 为符号的特普利茨算子。(a) 线性映射 $M_{f}$ 与 $T_{f}$ 连续。$M_{f}$ 的谱是 f 的傅里叶系数 $c_{n} = \langle f | e_{n} \rangle$ 所成之集的闭包。自同态 $M_{f}$ 是弗雷德霍姆自同态，当且仅当它是里斯自同态。

**b)** 自同态 $T_{e_{n}}$ （其中 $n \in Z$ ）都是弗雷德霍姆自同态，且 $\text{ind}(\mathrm{T}_{e_{n}}) = -n$ 对所有 $n \in Z$ 成立。

**c)** $\mathrm{T}_{\overline{f}} = \mathrm{T}_f^*$ 对每个函数 $f\in \mathrm{L}^{\infty}(\mathbf{S}_1)$ 都成立。

**d)** 若 $T_{f}$ 是同构，则 $M_{f}$ 是同构，且 f 在 $\mathrm{L}^{\infty}(\mathbf{S}_{1})$ 中可逆。由此推出 $M_{f}$ 的谱包含于 $T_{f}$ 的谱，且 $\|T_{f}\|=\|f\|$ 。

**e)** 设 $f \in \mathcal{C}(\mathbf{S}_1)$ 是连续函数，$g \in \mathrm{L}^{\infty}(\mathbf{S}_1)$ 。自同态 $\mathrm{T}_f\mathrm{T}_g - \mathrm{T}_{fg}$ 与 $\mathrm{T}_g\mathrm{T}_f - \mathrm{T}_{gf}$ 是紧算子。（先考虑 $f = e_n$ 的情形。）

**f)** 设 $\mathcal{C}alk(\mathrm{F})$ 是 F 的卡尔金代数，$\pi\colon\mathcal{L}(\mathrm{F})\to\mathcal{C}alk(\mathrm{F})$ 是典范投影。证明 $f\mapsto\pi(\mathrm{T}_{f})$ 是从 $\mathcal{C}(\mathbf{S}_{1})$ 到 $\mathcal{C}alk(\mathrm{F})$ 中的对合代数的单态射。（为证单性，可利用 I, p. 31 的命题 1。）

$g)$ 设 $f \in \mathcal{C}(\mathbf{S}_1)$ 。则 $\mathrm{T}_f$ 是弗雷德霍姆自同态，当且仅当 $f$ 在 $\mathbf{S}_1$ 上不取零值。（利用 I, p. 106 的命题 5。）

$h)$ 设 $f \in \mathcal{C}(\mathbf{S}_1)$ 且 $f$ 在 $\mathbf{S}_1$ 上不取零值。$\mathrm{T}_f$ 的指标等于 $n \in \mathbf{Z}$ ，当且仅当道路 $t \mapsto f(e^{2i\pi t})$ （在 $\mathbf{C} - \{0\}$ 中）同伦于道路 $t \mapsto e_n(t)$ （参见 TA, III, p. 229, 定义 1）。

## 解答

**(a)** 乘法算子和压缩算子都连续，且 $\|T_f\|\le\|M_f\|=\|f\|_\infty$。$M_f$ 的谱是 $f$ 的本质值域：当 $\lambda$ 有正距离离开本质值域，$(f-\lambda)^{-1}\in L^\infty$ 给出逆；若 $\lambda$ 在本质值域中，取支撑于 $|f-\lambda|<\varepsilon$ 的单位向量，得到近似本征向量。题面所说的 Fourier 系数闭包一般不同，例如 $f=1$ 时该闭包是 $\{0,1\}$，而谱只有 $\{1\}$。又若零集有正测度，核无限维；若零集测度零而本质下界为零，则该单射的像不闭。故在本题无原子测度下，$M_f$ Fredholm 当且仅当它可逆，可逆蕴含本书定义的 Riesz 性，反向由定义。

**(b)** $T_{e_n}$ 对 $n\ge0$ 为单边移位 $S$ 的 $n$ 次幂，对 $n<0$ 为 $S^*$ 的 $-n$ 次幂。其核与余核立即可算。按题面使用的核减余核约定，指标为 $-n$；按 III.43 正文的相反约定，指标为 $n$。

**(c)** 对 $h,k\in F$，有 $\langle T_fh,k\rangle=\langle M_fh,k\rangle=\langle h,M_{\bar f}k\rangle=\langle h,T_{\bar f}k\rangle$。

**(d)** 若 $T_f$ 可逆，则 $\|fh\|_2\ge\|T_fh\|_2\ge c\|h\|_2$ 对 $h\in F$ 成立。任一三角多项式乘以充分高次的 $e_N$ 就属于 $F$，而该乘法不改变范数，也与 $M_f$ 交换。由稠密性，下界延拓到整个 $E$。这迫使 $|f|\ge c$ 几乎处处，所以 $M_f$ 可逆且 $f^{-1}\in L^\infty$。将论证应用于 $f-\lambda$，得谱的包含。由于 $M_f$ 正规，谱半径为 $\|f\|_\infty$，所以 $\|T_f\|\ge r(T_f)\ge\|f\|_\infty$，结合 (a) 得等号。

**(e)** $T_fT_g-T_{fg}=-pM_f(1-p)M_g|_F$。若 $f=e_n$，$pM_f(1-p)$ 的像维数有限，因为只有有限个负指数可经移位进入非负指数。另一乘积差中，$(1-p)M_f|_F$ 也同样有限秩。因此对三角多项式成立。连续 $f$ 可由它们一致逼近，算子相应在范数中收敛，故两差紧。

**(f)** (c, e) 给出保伴随的含幺代数态射。若 $T_f$ 紧，则 $e_n$ 弱收敛到零，故 $\|T_fe_n\|\to0$。但写 Fourier 系数为 $\widehat f(k)$，有 $\|T_fe_n\|^2=\sum_{k\ge-n}|\widehat f(k)|^2\to\|f\|_2^2$，所以 $f=0$。对连续函数这就是处处为零，故单射。

**(g)** 由含幺 $C^*$ 子代数的谱不变性，$\pi(T_f)$ 可逆当且仅当 $f$ 在 $C(S_1)$ 内可逆，即处处非零。再用 Fredholm 的模紧逆判据。

**(h)** 设 $k$ 是 $t\mapsto f(e^{2\pi it})$ 的绕数。闭路径分类表明它在 $\mathbb C^*$ 中同伦于 $t\mapsto e^{2\pi ikt}$。这样的同伦是连续非零符号之间的一条一致范数路径，故由 (g) 给出 Fredholm 路径，指标恒定。由 (b)，按题面的指标符号有 $\operatorname{ind}T_f=-k$，所以题面若保留这个符号，指数为 $n$ 应对应 $e_{-n}$。若用 III.43 的符号，则指标为 $k$，(h) 的 $e_n$ 原样成立。

---
