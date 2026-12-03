## 题面

在第 II 章的所有习题中，我们按照 II，第 236 页推论 3，把 $R^{n}$（相应地，$(\mathbf{R}/\mathbf{Z})^{n}$、$Z^{n}$）的对偶与 $R^{n}$（相应地，$Z^{n}$、$(\mathbf{R}/\mathbf{Z})^{n}$）等同。对 $R^{n}$ 中的 x 与 y，我们记 $x \cdot y = \sum_{i} x_{i} y_{i}$。我们置 T = R/Z，并给 T 赋以其实 Lie 群结构（LIE，III，第 105 页，命题 11）。我们常把函数 f 的 Fourier 变换记作 $\widehat{f}$。

我们用 μ 表示 G 的一个 Haar 测度，用 B 表示 e 在 $\widehat{G}$ 中的邻域滤子。

**a)** 设 U 为 e 在 G 中的一个可积的开邻域。存在函数 $a \in \mathrm{L}^{1}(\mathrm{G})$，$a \geqslant 0$，积分为 1，在 U 之外为零，使得 $\mathcal{F}(a) \in \mathrm{L}^{1}(\widehat{\mathrm{G}})$，并且

$$
\int_ {\mathrm{G}} a (x) ^ {2} d x \leqslant \frac {2}{\mu (\mathrm{U})}.
$$

（设 V 为 e 的紧邻域，使得 $V \subset U$，$\mu(U) < \sqrt{2}\mu(V)$；设 W 为 e 的紧对称邻域，使得 $VW^{2} \subset U$；取 $a = \lambda f * g$，其中 $\lambda$ 是一个 > 0 的常数，f、g 是集合 VW 与 W 的特征函数。）

**b)** 若 $f \in \mathrm{L}^{\infty}(\mathrm{G})$，我们用 $\mathrm{A}(f)$ 表示 $\widehat{G}$ 中属于由 f 生成的、平移不变的弱闭向量子空间（$\mathrm{L}^{\infty}(\mathrm{G})$ 的）的元素所成的集合。若 $f, g \in \mathrm{L}^{\infty}(\mathrm{G})$，则

$$
\mathrm{A} (f g) \subset \overline {{\mathrm{A} (f) \mathrm{A} (g)}}.
$$

（设 U 为 $e$ 的邻域。证明 $fg$ 是 $\widehat{G}$ 中属于 $\mathrm{A}(f)\mathrm{UA}(g)\mathrm{U}$ 的元素的线性组合的弱极限。）

**c)** 设 $g \in \mathrm{L}^{\infty}(\mathrm{G})$，K 为 $\widehat{G}$ 的紧子集，f 为 $\mathrm{L}^{1}(\mathrm{G})$ 中的函数，使得 $\mathcal{F}(f)$ 在 $\mathrm{A} = \mathrm{A}(g)$ 上及在 K 之外为零。对每个 $V \in B$，设 $\omega(V)$ 为 $|\mathcal{F}(f)|$ 在 AV 上的上确界。若

$$
\operatorname * {l i m i n f} _ {\mathfrak {B}} \frac {\omega (\mathrm{V}) ^ {2} \mu ((\mathrm{AV} - \mathrm{A}) \cap \mathrm{K})}{\mu (\mathrm{V})} = 0,
$$

则 $\langle f,g\rangle=0$。（设 $\varepsilon>0$。存在 G 的紧子集 H 使得 $\int_{G-H}|f|dx\leqslant\varepsilon$。于是存在 e 在 $\widehat{G}$ 中的开邻域 U，使得 $|\langle x,\widehat{x}\rangle-1|\leqslant\varepsilon$（对 $x\in H$，$\widehat{x}\in U$）。把 a) 应用于 $\widehat{G}$ 与 U，得到一个函数 $a\in L^{1}(\widehat{G})$。设 $b=\mathcal{F}(a)\in L^{1}(G)$。利用 b)，证明 $\mathcal{F}(bg)$ 在 AU 之外为零。另一方面，

$$
\left| \int_ {\mathrm{G}} f g d x - \int_ {\mathrm{G}} f g b d x \right| \leqslant \varepsilon (\| f \| _ {1} + 2) \| g \| _ {\infty}
$$

并且，由于 $f, gb \in \mathrm{L}^{2}(\mathrm{G})$，

$$
\int_ {\mathrm{G}} f g b d x = \int_ {\widehat {\mathrm{G}}} \mathcal {F} (f) \mathcal {F} (g b) d \widehat {x} = \int_ {(\mathrm{AU-A}) \cap \mathrm{K}} \mathcal {F} (f) \mathcal {F} (g b) d \widehat {x}.
$$

把最后这个表达式的绝对值用下式界定：

$$
2 \| g \| _ {\infty} \frac {\omega (\mathrm{U}) \sqrt {\mu ((\mathrm{AU} - \mathrm{A}) \cap \mathrm{K})}}{\sqrt {\mu (\mathrm{U})}}
$$

即可完成证明。）

$d)$ 设 I 为 $\mathrm{L}^1 (\mathrm{G})$ 的闭理想，$\mathrm{A} = \mathrm{V}(\mathrm{I})$，$f$ 为 $\mathrm{L}^1 (\mathrm{G})$ 中的函数，使得 $\mathcal{F}(f)$ 在 A 上为零，S 为 $\mathcal{F}(f)$ 不为零的点所成的集合，$\mathrm{S}'$ 为 S 的边界，B 为含于 $\mathrm{S} \cap \mathrm{A}$ 的最大完满集。对 $\mathrm{V} \in \mathfrak{B}$，设 $\omega (\mathrm{V})$ 为 $|\mathcal{F}(f)|$ 在 AV 上的上确界。我们假设 B 的每个点在 $\widehat{\mathrm{G}}$ 中有一个邻域 K，使得

$$
\operatorname * {l i m i n f} _ {\mathfrak {B}} \frac {\omega (\mathrm{V}) ^ {2} \mu ((\mathrm{AV-A}) \cap \mathrm{K})}{\mu (\mathrm{V})} = 0.
$$

则 $f \in I$。（利用 $L^1(G)$ 满足 Ditkin 条件这一事实，并按 I，第 94 页，命题 5 的方式论证；设 $G' = \widehat{G} \cup \{\infty\}$ 为 $\widehat{G}$ 的 Alexandroff 紧化，并设 N 为满足如下条件的 $\chi \in G'$ 所成的集合：$\mathcal{F}(f)$ 不属于 $\mathcal{F}(I)$（在 $\chi$ 的一个邻域中）。首先证明 $N \subset B \cup \{\infty\}$。然后，利用 $c$ )，证明 $N \subset \{\infty\}$。最后，证明 $N = \varnothing$。）

**e)** 设 I 为 $\mathrm{L}^{1}(\mathbf{R}^{n})$ 的闭理想，A = V(I)，f 为 $\mathrm{L}^{1}(\mathbf{R}^{n})$ 中的函数，使得 $\mathcal{F}(f)$ 在 A 上为零。对 h > 0，设 $A_{h}$ 为 $R^{n}$ 中在 A 之外且与 A 的距离小于 h 的点所成的集合，并设 $\omega(h) = \sup_{x \in \mathrm{A}_{h}} |\mathcal{F}(f)(x)|$。若

$$
\liminf _ {h \to 0} \frac {\omega (h) ^ {2} \mu (\mathrm{A} _ {h})}{h ^ {n}} = 0
$$

则 $f\in \mathrm{I}$。（利用 $d$ )。）

$f)$ 设 $f \in \mathrm{L}^{1}(\mathbf{R})$，$\alpha \in]0,1[$，并设 $\int_{\mathbf{R}} |y|^{\alpha}| f(y)| dy < +\infty$。则存在常数 $k$，使得 $|\mathcal{F}(f)(x+h)-\mathcal{F}(f)(x)| \leqslant kh^{\alpha}$（对所有 $x \in \mathbf{R}$ 以及每个 $h \in \mathbf{R}$）。

$g)$ 设 I 为 $\mathrm{L}^1 (\mathbf{R})$ 的闭理想，$f$ 为 $\mathrm{L}^1 (\mathbf{R})$ 中的函数，使得 $\mathcal{F}(f)$ 在 $\mathrm{V(I)}$ 上为零。若

$$
\int_ {\mathbf {R}} | y ^ {1 / 2} f (y) | d y <   + \infty ,
$$

则我们有 $f \in I$。（利用 e) 与 f)。）

## 解答

用双线性对偶 $\langle f,g\rangle=\int fg$。记 $\mathcal F_+f(\chi)=\int f(x)\chi(x)\,dx$，并记 $\mathcal F_-$ 为取共轭特征标的变换。这样 $\mathcal F_+f$ 直接与题中的特征标子空间配对，双线性 Plancherel 公式为 $\int fh=\int \mathcal F_+f\,\mathcal F_-h$。换用共轭约定时，同时反转相应频率即可。以 $m$ 记对偶 Haar 测度。公式中的 $AV-A$ 是集合差 $AV\setminus A$。

**a)** 由 Haar 测度正则性选紧单位元邻域 $V\subset U$，使 $\mu(V)>\mu(U)/\sqrt2$。再选紧对称单位元邻域 $W$ 使 $VW^2\subset U$。令
$$
a=\frac{1_{VW}*1_W}{\mu(VW)\mu(W)}.
$$
$a$ 非负，积分为 $1$，支集在 $U$。由 Plancherel 与 Cauchy–Schwarz，其 Fourier 变换作为两个 $L^2$ 变换的乘积而可积。又 $a\le1/\mu(VW)$，故 $\int a^2\le1/\mu(VW)\le1/\mu(V)<2/\mu(U)$。

**b)** 记 $W_f$ 为包含 $f$ 的最小平移不变弱星闭子空间。由 II.258 页命题 5 a)，对每个单位元开邻域 $U$，$f$ 是来自 $A(f)U$ 的特征标线性组合的弱星极限，$g$ 也同样可用 $A(g)U$ 逼近。固定有界函数时，与它相乘是弱星连续的。先固定 $A(f)U$ 中的单个特征标并逼近 $g$，再逼近 $f$，得到 $fg$ 属于来自 $A(f)UA(g)U$ 的特征标的弱星闭线性张成。该空间平移不变，故包含 $W_{fg}$。II.258 页的恒等式 $A(Y(F))=F$ 表明 $A(fg)\subset\overline{A(f)UA(g)U}$。对所有小的 $U$ 取交集，得到 $\overline{A(f)A(g)}$。这里可用对称单位元邻域 $D$ 使 $D^3$ 任意小，从而在 $\overline{A(f)A(g)}$ 之外的点也置于某个 $\overline{A(f)A(g)D^2}$ 之外。

**c)** 下面的估计允许 $A$ 是任一包含 $A(g)$ 的闭集，只要 $\mathcal F_+f$ 在 $A$ 上为零。给定 $\varepsilon>0$，选 $G$ 中紧集 $H$ 使 $\int_{G\setminus H}|f|\le\varepsilon$，并取充分小的单位元邻域 $U_0$，使 $|\chi(x)-1|\le\varepsilon$ 对 $x\in H,\ \chi\in U_0$ 成立。对任一包含在 $U_0$ 中、有限正测度的可测邻域 $V$，取紧子集 $C\subset V$ 使 $m(C)\ge m(V)/2$。令
$$
b(x)=m(C)^{-1}\int_C \chi(x)\,dm(\chi).
$$
则 $|b|\le1$，且在 $H$ 上 $|b-1|\le\varepsilon$。由 Plancherel，$\|b\|_2=m(C)^{-1/2}$。又 $b$ 是来自 $C$ 的特征标的弱星平均，故 $A(b)\subset C$。由 b)，$A(bg)\subset A C$，后者闭，因为 $A$ 闭且 $C$ 紧。

由于 $bg\in L^2$，其 $\mathcal F_-$ 在 $AC$ 外几乎处处为零。详言之，对 $AC$ 外任一紧邻域中支撑的局部截断 $\mathcal F_+u$，II.252 页命题 2 应用于 $W_{bg}^{\perp}$ 表明 $u$ 消灭 $bg$ 的所有平移，故 $\mathcal F_+u\,\mathcal F_-(bg)=0$ 几乎处处。用紧集的有限覆盖及正则性得到所述支集包含。另一方面 $\mathcal F_+f$ 连续且有紧支集，因此 $f\in L^2$。于是
$$
\begin{aligned}
|\langle f,g\rangle-\langle f,bg\rangle|
 &\le\varepsilon(\|f\|_1+2)\|g\|_\infty,\\
|\langle f,bg\rangle|
 &\le\omega(V)\,m((AV\setminus A)\cap K)^{1/2}
       \|g\|_\infty\bigl(2/m(V)\bigr)^{1/2}.
\end{aligned}
$$
第一式在 $H$ 内外分别估计。第二式按 Plancherel 只在 $(AC\setminus A)\cap K$ 积分，再用 Cauchy–Schwarz 与 $C\subset V$。由题设的下极限，可在任意给定的 $U_0$ 内取 $V$ 使第二项任意小。最后令 $\varepsilon\downarrow0$。

**d)** 题面将 $S$ 写成 $\mathcal F_+f$ 非零之点，遂 $S\cap A=\varnothing$，会令条件恒真。练习 12 的 $\overline I$ 与其中所取的 $f\in J\setminus\overline I$ 否定了这个字面版本。按法文原版 II.315 页，$S$ 是零点集。以下证明还允许将 $B$ 取为 $\partial S\cap A$ 中的最大完满集。

记 $N$ 为在一点的任何邻域中，$\mathcal F_+f$ 都不能与某个 $I$ 中元素的变换相等的点集，允许加上无穷远点。由 I.93 页引理 1 与 Ditkin 条件，$N$ 是闭的且无孤立点。局部截断说明有限点部分包含于 $A$，而在 $\operatorname{int} S$ 中已有零函数作为局部表示。因此 $N$ 的有限点部分是包含在 $\partial S\cap A$ 中的完满集，故属于 $B$。

任取这样的有限点 $\chi$，由题设取它的紧邻域 $K$，可先把原邻域缩小成紧邻域。取 $h\in L^1$，使 $\mathcal F_+h$ 支持在 $K$ 内并在 $\chi$ 的邻域上为 $1$，令 $u=f*h$。对每个 $g\in I^\perp$，$A(g)\subset V(I)=A$。$u$ 的变换在 $A$ 上消失，支集含在 $K$，且其 $\omega$ 至多为 $\|\mathcal F_+h\|_\infty$ 乘 $f$ 的 $\omega$。因此 c) 的加强估计给出 $\langle u,g\rangle=0$。由双极定理，$u\in I$，与 $\chi\in N$ 矛盾。现在 $N$ 至多包含无穷远点，由无孤立点性质得 $N=\varnothing$。II.252 页的局部至整体判据给出 $f\in I$。

**e)** 在 d) 中取 $V$ 为半径 $h$ 的开球，则 $AV\setminus A=A_h$，且 $\mu(V)=c_n h^n$。任意局部紧邻域 $K$ 的相交测度至多为 $\mu(A_h)$，故 e) 的假设给出 d) 所需的每个局部下极限。

**f)** 由 $|e^{iu}-1|\le\min(2,|u|)\le 2|u|^\alpha$，
$$
|\widehat f(x+h)-\widehat f(x)|
\le 2(2\pi)^\alpha |h|^\alpha\int_{\mathbf R}|y|^\alpha|f(y)|\,dy.
$$
这里对任意符号的 $h$ 应写 $|h|^\alpha$。

**g)** 取 $\alpha=1/2$。若 $A=\varnothing$，Wiener 定理给出 $I=L^1$。否则对 $A_h$ 中每一点选一个距离小于 $h$ 的 $A$ 中点，用 f) 和 $\widehat f|_A=0$ 得 $\omega(h)\le C\sqrt h$。对任一紧集 $K$，随 $h\downarrow0$，$A_h\cap K$ 的测度趋于 $0$，因为这些有限测度集下降至空集。故
$$
\frac{\omega(h)^2\mu(A_h\cap K)}{2h}
\le \frac{C^2}{2}\,\mu(A_h\cap K)\longrightarrow0.
$$
这满足 d) 的局部条件，从而 $f\in I$。

---
