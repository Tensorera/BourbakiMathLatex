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

**a)** 设 δ > 0。若 p 是一个充分大的素数，且 A 是 Z/pZ 的子集并满足 Card(A) ≥ δp，则 A 含一个长度为 3 的算术级数。（改编前一习题的方法。）

**b)** 设 $\delta > 0$。若 N 是充分大的整数且 A $\subset \{1, \ldots, N\}$ 满足 $\operatorname{Card}(A) \geqslant \delta N$，则 A 含一个长度为 3 的算术级数。（适当选取 $p$（作为 N 的函数）化归为前一问题的情形。）

## 解答

证明一个区间上的密度增长引理，然后同时解决两问。设 $I=[1,L]$、$A\subset I$、$\alpha=|A|/L\ge\delta$，且 $A$ 无非平凡三项等差数列。用 Bertrand 定理选 $4L<p<8L$，把 $I$ 嵌入 $\mathbf Z/p\mathbf Z$。本区间内的模 $p$ 三项等差关系都是整数关系，因为 $|x+z-2y|\le2L<p$。写 $f=1_A-\alpha1_I$，有均值零，$\|f\|_2\le1$。在模 $p$ 用上一题的 $\Lambda$。它在三变量均为 $1_I$ 时由取 $1\le x,h\le\lfloor L/4\rfloor$ 得绝对常数的正下界，而 $\Lambda(1_A,1_A,1_A)=|A|/p^2$。把三变量依次从 $\alpha1_I$ 换到 $1_A$，差是三项含 $f$ 的式。上一题 b) 的估计允许对三槽中的任一槽使用 Fourier 上确界范数，其他两项的 $L^2$ 范数至多 $1$。故对充分大的 $L$ 存在非零频率 $t$，使 $|\widehat f(t)|\ge c\delta^3$，其中 $c>0$ 是绝对常数。

Dirichlet 鸽笼法给 $1\le q\le\lceil\sqrt p\rceil$ 且 $\|qt/p\|_{\mathbf R/\mathbf Z}\le 1/\lceil\sqrt p\rceil$。把 $I$ 依模 $q$ 的剩余类切成等差数列，再切成长度 $K=\lfloor p^{1/4}\rfloor$ 的整块。舍下的尾部共至多 $qK=O(p^{3/4})$ 点，而每整块的相位 $e^{-2\pi itx/p}$ 变化为 $O(K/\sqrt p)$。因此对充分大的 $L$，
$$
\sum_{\text{整块 }B}\left|\sum_{x\in B} f(x)\right|\ge c\delta^3p/2.
$$
所有整块的和相加为 $O(p^{3/4})$，因为 $f$ 在 $I$ 上总和为零。于是所有正块和相加至少 $c'\delta^3p$，某个整块上 $A$ 的密度至少 $\alpha+c'\delta^3$。把该块仿射改标为 $[1,K]$，保留无三项数列性质，可以重复。对固定 $\delta$，只需有限次增长就会超过密度 $1$。各步的 $K\gg L^{1/4}$，所以足够大的初始 $L$ 保证所有所需迭代都可作，证明 b)。

对 a)，把模 $p$ 的集合取代表于 $[1,p]$，应用 b)。得到的整数等差数列公差非零且绝对值小于 $p$，故在模 $p$ 仍非平凡。

---
