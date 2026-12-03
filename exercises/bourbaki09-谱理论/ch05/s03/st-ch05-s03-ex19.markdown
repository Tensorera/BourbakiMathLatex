## 题面

设 $n \geqslant 2$ 为整数。考虑实李群 $\mathrm{G} = \mathbf{SL}(n, \mathbf{R})$ 。用 N 与 H 表示 G 中元素分别为分块形式

$$
\left( \begin{array}{c c} \operatorname{Id} _ {n - 1} & x \\ 0 & 1 \end{array} \right), \quad (x \in \mathbf {R} ^ {n - 1}), \qquad \left( \begin{array}{c c} g & 0 \\ 0 & 1 \end{array} \right), \quad (g \in \mathbf {S L} (n - 1, \mathbf {R}))
$$

的闭子群。群 N 与 $R^{n-1}$ 等同，群 H 与 $\mathbf{SL}(n-1,\mathbf{R})$ 等同。

**a)** 设 $\pi$ 为 G 在复希尔伯特空间 E 中的酉表示。E 的元素 $x$ 在 G 下不变，当且仅当它在 N 下不变。

**b)** 若 $n \geqslant 3$ ，则群 G 具有性质 ]T[。（把上一问题的结果与上一习题结合起来。）

**c)** 若 $n \geqslant 3$ ，则群 $\widetilde{G} = R^{n} \rtimes G$ 具有性质 ]T[。（设 $\pi$ 为满足 $1_{\widetilde{G}} \leqslant \pi$ 的酉表示；由上一问题，存在非零向量 $x \neq 0$ ，它被 $\widetilde{G}$ 的子群 G 保持不变；证明相应的矩阵系数是常数。）

**d)** 若 $n \geqslant 3$ ，则群 $\mathbf{SL}(n, \mathbf{Z})$ 具有性质 ]T[。（利用 INT, VII, p. 116 的习题 7。）

**e)** 设 $n \geqslant 3$ 。群 $\mathbf{SL}(n, \mathbf{Z})$ 是有限生成的。设 H 为 $\mathbf{SL}(n, \mathbf{Z})$ 的有限指标正规子群所成的族；它是无限的。对 $\mathbf{SL}(n, \mathbf{Z})$ 的每个有限生成子集 S，凯莱图族 $(\mathcal{G}(\mathbf{SL}(n, \mathbf{Z})/\mathrm{H}, \mathrm{SH}/\mathrm{H}))_{\mathrm{H} \in \mathcal{H}}$ 是一个扩展图族（参见 TA, 2, p. 221, 习题 7 及 IV, p. 323 的习题 16）。

## 解答

**(a)** 必要性显然。若 $x$ 被 $N$ 固定，则对每个 $i<n$，它被作用于第 $i,n$ 坐标的嵌入 $SL_2(\mathbb R)$ 中的上三角幺幂子群固定。第 18 题说明它被整个这个 $SL_2$ 固定，特别是被 $I+tE_{in}$ 与 $I+tE_{ni}$ 固定。对 $i,j<n$ 且 $i\ne j$，相应初等矩阵的交换子给 $I+tE_{ij}$。全部这些初等矩阵生成 $SL_n(\mathbb R)$（高斯消元），故 $x$ 被 $G$ 固定。

**(b)** 若 $n\ge3$，子群 $N\rtimes H$ 就是第 17 题中以 $n-1\ge2$ 为维数的群。若 $1_G\le\pi$，限制到它仍弱包含平凡表示，由第 13 题 (d) 有任意紧集上的近似不变向量。第 17 题给真正的非零 $N$-不变向量，(a) 使它 $G$-不变，故 $G$ 有性质 (T)。

**(c)** 对 $\widetilde G$ 的任一弱包含平凡表示的 $\pi$，限制到 $G$ 并用 (b) 得非零 $G$-不变向量 $x$。它在平移子群 $\mathbb R^n$ 上的对角系数对 $SL_n(\mathbb R)$ 的线性作用不变，因为 $x$ 被 $G$ 固定。这个作用在非零向量上传递，所以系数在非零向量上常值，由连续性该值为 $\|x\|^2$。第 1 题使 $x$ 也被平移子群固定，因此被整个 $\widetilde G$ 固定。

**(d)** $SL_n(\mathbb Z)$ 是 $SL_n(\mathbb R)$ 的格，即齐性商具有有限不变测度（题引 INT 的格体积结论）。将第 16 题用到这个格与 (b)，得到 $SL_n(\mathbb Z)$ 有性质 (T)。

**(e)** 由第 14 题，此离散群有限生成。模 $p^k$ 的主合同子群为有限指标正规子群，且指标严格增长，因为 $I+p^k E_{12}$ 在第 $k$ 个中而不在第 $k+1$ 个中。故所列族无限且商大小无界。

将给定有限生成集 $S$ 对称化（通常 Cayley 图本来就取无向边）。由第 15 题，有 $\varepsilon>0$ 使 $S$ 为 Kazhdan 集。对任意有限商 $Q$，其正则表示的零均值空间没有不变向量，所以对每个此空间中的 $f$，至少一个 $s\in S$ 满足 $\|\lambda(s)f-f\|_2\ge\varepsilon\|f\|_2$。因此对于平均邻接算子 $P=|S|^{-1}\sum_{s\in S}\lambda(s)$，
$$
\langle f,(I-P)f\rangle
=\frac1{2|S|}\sum_{s\in S}\|\lambda(s)f-f\|_2^2
\ge\frac{\varepsilon^2}{2|S|}\|f\|_2^2.
$$
对 $A\subset Q$ 且 $|A|\le|Q|/2$，取 $f=1_A-|A|/|Q|$，其范数平方至少为 $|A|/2$，而左边是出界边数（带生成元标签计数）除以 $|S|$。故出界边数至少 $\varepsilon^2|A|/4$。去掉重边时至多损失固定的 $|S|$ 因子，且度有同一上界，所以这些 Cayley 图有一致正扩张常数，正是扩展图族。

---
