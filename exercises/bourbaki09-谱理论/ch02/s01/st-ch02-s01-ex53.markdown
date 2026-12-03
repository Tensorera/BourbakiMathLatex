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

设 $f\in \mathcal{L}^1 (\mathbf{T})$

**a)** 设 $k \geqslant 1$ 是整数，并假设 $f \in \mathcal{C}^{k}(\mathbf{T})$。f 的 Fourier 级数在 $\mathcal{C}^{k-1}(\mathbf{T})$ 中收敛到 f。若 $k \geqslant 2$，则 f 的 Fourier 级数在 $\mathcal{C}(\mathbf{T})$ 中绝对收敛到 f。

**b)** 对每个整数 $N \geqslant 1$，设 $f_{N}$ 是 T 上满足下式的函数：

$$
f_{\mathrm{N}}(t) = \sum_{\substack{h\in \mathbf{Z}\\ |h|\leqslant \mathrm{N}}}\widehat{f} (h)e^{2i\pi ht}\Bigl (1 - \frac{|h|}{\mathrm{N}}\Bigr)
$$

（对 $t \in T$）。设 $X \subset T$ 是一个使 f 在其上的限制连续的集合。证明 $f_{N}$ 在 X 上一致收敛到 f。

**c)** 设 $X \subset T$ 是一个开集，使得 f 在 X 上的限制是 $C^{1}$ 类的。证明 f 的 Fourier 级数在 X 上对称地一致收敛到 f。

## 解答

**(a)** 对 $0\le j\le k-1$，$f^{(j+1)}\in L^2$，由 Parseval 与分部积分，
$$
\sum_{h\ne0}|(2\pi i h)^j\widehat f(h)|
\le\left(\sum_{h\ne0}\frac1{4\pi^2 h^2}\right)^{1/2}\|f^{(j+1)}\|_2<\infty.
$$
所以对各阶 $j$ 都有一致绝对收敛。极限与 $f^{(j)}$ 的 Fourier 系数相同，由唯一性即 $f^{(j)}$，故在 $C^{k-1}$ 中收敛。第二个断言亦得，实际上 $k=1$ 时已成立。

**(b)** 题面的子空间连续性不足以推出结论。取 $f=1_{(0,1/2)}$、$X=(0,1/2)$，则 $f|_X=1$。对每个 $N$，由 Fejér 核的偶性 $f_N(0)=1/2$，而 $f_N$ 连续，所以 $\sup_{t\in X}|f_N(t)-1|\ge1/2$。就算改为逐点结论，仅知道限制连续也不够，例如给 $f$ 指定 $f(0)=1$ 而取 $X=\{0\}$。

成立的局部版本是：$f_N$ 在任一由 $f$ 的环境连续点组成的紧集 $K$ 上一致趋 $f$。由紧性和各点的连续性，可取 $\delta>0$，使所有 $x\in K$、$d(y,0)<\delta$ 都有 $|f(x-y)-f(x)|<\varepsilon$。Fejér 核非负、积分为一，球内的卷积差至多 $\varepsilon$；在 $d(y,0)\ge\delta$ 上，核为 $O_\delta(1/N)$，故这一部分差一致受 $C_\delta(\|f\|_1+\sup_K|f|)/N$ 控制。令 $N\to\infty$ 后再令 $\varepsilon\to0$。

**(c)** 同一 $f$ 和 $X$ 也反驳整个开集上的一致收敛，因为 Dirichlet 核偶且积分为一，每个对称部分和在 $0$ 都等于 $1/2$。正确结论是在 $X$ 的紧子集上对称一致收敛。为证此结论，固定 $K\Subset X$，用光滑截断取 $g\in C^1(\mathbb T)$，使它在 $K$ 的一个邻域等于 $f$。其部分和由 (a) 一致趋 $g$。余项 $u=f-g$ 在该邻域消失。取小 $\delta>0$，当 $x\in K$、$d(y,0)<\delta$ 时 $u(x-y)=0$。因
$$
D_N(y)=\frac{e^{2\pi i(N+1)y}-e^{-2\pi iNy}}{e^{2\pi iy}-1},
$$
$S_Nu(x)$ 是 $L^1$ 函数 $y\mapsto 1_{\{d(y,0)\ge\delta\}}u(x-y)/(e^{2\pi iy}-1)$ 的两个 Fourier 系数之差。该族在 $x\in K$ 时为 $L^1$ 的紧集，由平移连续和分母远离零得到。Riemann–Lebesgue 引理结合有限范数网，说明这两个高频系数在 $x$ 上一致趋零。

---
