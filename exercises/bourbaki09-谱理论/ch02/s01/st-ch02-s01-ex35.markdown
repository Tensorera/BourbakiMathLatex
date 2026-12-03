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

**a)** 对每个整数 $N \geqslant 1$、每个复数族 $(a_{n})_{1 \leqslant n \leqslant N}$ 以及每个整数 $H \geqslant 1$，有

$$
\left|\sum_{n = 1}^{N}a_{n}\right|^{2}\leqslant \left(1 + \frac{N + 1}{H}\right)\sum_{|h| <   H}\left(1 - \frac{|h|}{H}\right)\sum_{\substack{1\leqslant n\leqslant N\\ 1\leqslant n + h\leqslant N}}a_{n + h}\overline{a}_{n}
$$

（“van der Corput 不等式”。）（置 $a_{n}=0$（若 $n$ 不介于 1 与 N 之间）；写 $\sum_{n}a_{n}=\sum_{n}a_{n+h}$（对 $0\leqslant h<\mathrm{H}$），对 $h$ 求和，然后应用 Cauchy–Schwarz 不等式。）

我们用 $\pi\colon\mathbf{R}\to\mathbf{R}/\mathbf{Z}$ 表示典范投影。称实数的序列 $(x_{n})$ 是模 1 一致分布的，如果测度序列 $(\nu_{n})$（在 $\mathbf{R}/\mathbf{Z}$ 上，由下式定义）

$$
\nu_ {n} (f) = \frac {1}{n} \sum_ {k = 1} ^ {n} f (\pi (x _ {k})), \quad f \in \mathscr {C} (\mathbf {R} / \mathbf {Z})
$$

淡收敛到 R/Z 上总质量为 1 的 Haar 测度。

**b)** 若对每个整数 $h \geqslant 1$，序列 $(x_{n+h} - x_n)_n$ 是模 1 一致分布的，则 $(x_n)$ 是模 1 一致分布的。（利用前一习题与 van der Corput 不等式。）

**c)** 设 $d \geqslant 1$ 是整数，并设 $P = \alpha_{d} X^{d} + \cdots + \alpha_{0} \in R[X]$ 是一个多项式，满足 $\alpha_{d} \notin Q$。则序列 $(\mathrm{P}(n))$ 是模 1 一致分布的。（对 $d \geqslant 1$ 用归纳法推理。）

## 解答

**a)** 将 $a_n$ 在 $[1,N]$ 外补零。$b_n=\sum_{j=0}^{H-1}a_{n+j}$ 的支集至多 $N+H-1$ 个点，且 $\sum_n b_n=H\sum_n a_n$。故
$$
H^2\left|\sum_n a_n\right|^2
\le (N+H-1)\sum_n|b_n|^2
=(N+H-1)\sum_{|h|<H}(H-|h|)\sum_n a_{n+h}\bar a_n.
$$
除以 $H^2$ 得到略强于题式的系数；相关和非负，因为等于 $\sum|b_n|^2/H$。

**b)** 对非零整数 $m$ 用 $a_n=e^{2\pi imx_n}$、$1\le n\le N$。固定 $H$，每个非零位移的相关和除以 $N$ 由 Weyl 判据趋零，零位移项为 $N$。将 a) 除以 $N^2$ 并令 $N\to\infty$，所得平均模平方的上极限至多 $1/H$。再令 $H\to\infty$，对每个 $m\ne0$ 用 Weyl 判据证毕。

**c)** $d=1$ 时对任一非零整数频率作等比和，分母因首项系数无理而非零。若 $d\ge2$，$P(X+h)-P(X)$ 的次数为 $d-1$，首项系数 $dh\alpha_d$ 仍无理。对每个 $h\ge1$ 用归纳假设，再用 b)。

---
