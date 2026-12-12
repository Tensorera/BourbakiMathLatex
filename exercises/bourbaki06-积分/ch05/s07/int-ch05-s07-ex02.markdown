## 题面

设 $\mathrm{T}$ 为局部紧空间，$\mathrm{X}$ 为 $\mathrm{T}$ 的局部紧子空间，$\mu$ 为 $\mathrm{T}$ 上的正测度；令 $\nu = \varphi_{\mathrm{X}} \cdot \mu = j(\mu_{\mathrm{X}})$（$j$ 为 $\mathrm{X}$ 到 $\mathrm{T}$ 中的典则单射）。

**a)** 证明：每个 $\mu_{\mathrm{X}}$ -可忽略的 $\mathbf{X}$ 的子集都是 $\nu$ -可忽略的。

**b)** 对每个数值函数 $g \geqslant 0$（定义在 $X$ 上），证明 $\int^{*} g \, d\mu_{X} = \int_{X}^{*} g \, d\nu$（利用 $a$ ) 与 §3 的公式 (7))。

**c)** 设 $\mathbf{g}$ 为定义在 $X$ 上的函数，取值于 $\overline{\mathbf{R}}$ 或一个 Banach 空间，$\mathbf{g}'$ 为 $\mathbf{g}$ 到 $T$ 上的延拓，它在 $T - X$ 上等于 0。为使 $\mathbf{g}$ 是 $\mu_{X}$ -可积的，必须且只需 $\mathbf{g}'$ 是 $\nu$ -可积的，此时 $\int \mathbf{g} d\mu_X = \int_X \mathbf{g} d\nu$（利用 $b$)）。

## 解答

**a)** 局部紧子空间在其闭包中开，所以可写 $X=U\cap F$，其中 $U$ 在 $T$ 中开而 $F$ 闭。设 $B\subset X$ 为 $\mu_X$ 零集。对每个 $\varepsilon>0$ 取 $X$ 中开集 $H$ 含 $B$，满足 $\mu_X(H)<\varepsilon$，再取 $T$ 中开集 $G\subset U$ 使 $H=G\cap X$。由习题 1 所用的开集公式，$\nu(G)=\mu_X(H)<\varepsilon$，故 $\nu^*(B)=0$。

**b)** 设 $g'$ 为正函数 $g$ 在 $T$ 上的零延拓。对 $T$ 上非负下半连续的 $h\ge g'$，限制到 $X$ 得到下半连续的上界，且 $\nu(h)=\mu_X(h|_X)$，由正测度的下半连续函数积分公式知
$\int^*g\,d\mu_X\le\int^*g'\,d\nu$。反之，设 $k$ 是 $X$ 上非负下半连续上界。取 $X=U\cap F$ 如上。在 $U$ 上令 $h=k$ 于 $X$，并在 $U\setminus F$ 令 $h=+\infty$，在 $T\setminus U$ 取零。对每个 $a\ge0$，$\{h>a\}$ 在 $U$ 中的补集正是 $X$ 中闭子水平集，后者亦在 $U$ 中闭，所以 $h$ 在 $T$ 上下半连续。它控制 $g'$ 且 $\nu(h)=\mu_X(k)$。取下确界得反向不等式。这里 $\int_X^*g\,d\nu$ 就是 $\int^*g'\,d\nu$。

**c)** §7 可测性命题和 $\mathbf1_X\nu=\nu$ 给出 $g$ 与 $g'$ 各自可测的等价性。也可用紧集上的连续限制来验证，因每一紧集上的测度由有相同测度的 $X$ 内紧子集逼近。代入 **b)** 中的 $\|g\|$（标量取绝对值），得到可积性的等价性。标量正负部分由相同公式给出积分相等。Banach 值情形对可积简单函数先用该等式，再在 $L^1$ 中逼近。

---
