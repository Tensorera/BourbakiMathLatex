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

对每个 $n \in Z$，我们用 $e_{n}$ 表示 T 的特征标 $x \mapsto e^{2i\pi nx}$。我们用 P 表示 $\mathcal{C}(\mathbf{T})$ 中由诸 $e_{n}$ 生成的子空间。

设 $a = (a_h)_{h \in \mathbf{Z}}$ 是一个复数族。共轭调和族是指族 $\widetilde{a} = (-i\mathrm{s}(h)a_h)_{h \in \mathbf{Z}}$，其中 $\mathrm{s}(h)$ 表示符号函数。

对 $f \in \mathrm{P}$，我们用 $\widetilde{f} \in \mathrm{P}$ 表示 $\mathbf{T}$ 上满足 $\mathcal{F}(\widetilde{f}) = \widetilde{\mathcal{F}(f)}$ 的函数（$f$ 的共轭调和函数）。

**a)** 设 $f \in P$ 满足 $\mathcal{F}(f)(0) = 0$ 且 f 取实值。对每个整数 $k \geqslant 1$，存在一个常数 $C_k$（与 f 无关），使得

$$
\| \widetilde {f} \| _ {2 k} \leqslant \mathrm{C} _ {k} \| f \| _ {2 k}.
$$

（注意 $g = f + i\tilde{f}$ 的 Fourier 系数的支集含于 $N^{*}$，写

$$
\mathcal {R} \left(\int_ {\mathbf {T}} g (x) ^ {2 k} d x\right) = 0
$$

并用二项式公式展开。）

**b)** 设 $1 < p < +\infty$。P 到 P 的映射 $f \mapsto \widetilde{f}$ 具有唯一的从 $\mathrm{L}^p(\mathbf{T})$ 到 $\mathrm{L}^p(\mathbf{T})$ 中的连续线性延拓，使得 $\mathcal{F}(\widetilde{f}) = \widetilde{\mathcal{F}(f)}$（对所有 $f \in \mathrm{L}^p(\mathbf{T})$）（参看习题 8）。（对 $p \geqslant 2$，利用前一问题与 Riesz 不等式（INT，IV，§6，习题 18）；对 $1 < p < 2$，利用对偶性。）

**c)** 前一问题的结论不能推广到 p = 1 的情形。（利用习题 30 的 b)。）

## 解答

写 $Hf=\widetilde f$。

**(a)** 当 $f$ 实且均值为零时，$Hf$ 也实，而 $f+iHf$ 只含严格正频率。其 $2k$ 次幂的均值为零。取实部并展开，令 $A=\|f\|_{2k}, B=\|Hf\|_{2k}$，由 Hölder 得
$$
B^{2k}\le\sum_{j=0}^{k-1}\binom{2k}{2j}A^{2k-2j} B^{2j}.
$$
若 $A=0$ 则显然；否则在 $B/A\ge1$ 时，右边除以 $A^{2k}$ 至多为 $2^{2k}(B/A)^{2k-2}$，从而给出一致界。

**(b)** 先去掉均值并分别对实部和虚部应用 (a)，得到 $H$ 在每个 $L^{2k}$ 上的一致算子界。三角多项式在这些空间稠密，由 Riesz–Thorin 内插得到 $p\ge2$ 的有界性。对三角多项式有 $\langle Hf,g\rangle=-\langle f,Hg\rangle$，因为乘子是纯虚的；与 $q=p/(p-1)>2$ 的估计对偶便得 $1<p<2$ 的估计。唯一延拓来自稠密性，逐个 Fourier 系数的连续性来自 $L^p\hookrightarrow L^1$，故乘子公式仍成立。

**(c)** 若在 $L^1$ 上有界，则可作用在 Poisson 核 $P_r$ 上，且 $\|P_r\|_1=1$。其 Fourier 系数为 $r^{|n|}$，对固定 $r<1$ 绝对求和，故
$$
HP_r(t)=\frac{2r\sin(2\pi t)}{1-2r\cos(2\pi t)+r^2}.
$$
在 $1-r\le t\le1/8$ 且 $r\uparrow1$ 时，分子至少为 $ct$，分母至多为 $Ct^2$。所以 $\|HP_r\|_1$ 至少按 $\log(1/(1-r))$ 增长，矛盾。

---
