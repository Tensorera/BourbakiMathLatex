## 题面

设 T 为局部紧空间，$\mu$ 为 T 上的正测度，f 为定义在 T 上的数值函数 $\geqslant 0$。在乘积空间 $T \times R$ 中，用 $D_{f}$ 表示点 $(t, x)$ 所成之集，其中 $0 \leqslant x \leqslant f(t)$；另一方面，设 $\nu$ 为 R 上的 Lebesgue 测度。

**a)** 证明：为使 $f$ 是 $\mu$ -可测的，必须且只需 $D_f$ 是关于乘积测度 $\lambda = \mu \otimes \nu$ 的可测集。（为证条件必要，证明：若 $f$ 是 $\mu$ -可测的，则对每个紧子集 $K$（含于 $T$），$D_f \cap (K \times R_+)$ 是一个 $\lambda$ -可忽略集与形如 $A \times I$ 的集所成的一个可数族之并，其中 $A$ 是 $\mu$ -可测的，$I$ 是 $R_+$ 的一个区间。为证条件充分，证明：若该条件满足，则对每个紧子集 $K$（含于 $T$），存在稠密集 $H \subset R_+$，使得对每个 $\alpha \in H$，$K \cap f^{-1}([\alpha, +\infty])$ 是 $\mu$ -可测的，这里要用命题 7 的推论 2。）

**b)** 证明：为使 $f$ 是 $\mu$ -可积的，必须且只需 $\mathrm{D}_f$ 是 $\lambda$ -可积的，且此时有 $\lambda(\mathrm{D}_f) = \int f d\mu$。此外，用 $g$ 表示 $\mathbf{R}_+$ 上由 $g(t) = \mu\left( f([t, +\infty]) \right)$ 定义的递减数值函数（可能等于 $+\infty$，当 $t = 0$ 时（Ch. IV, §5, 习题 29)），则有 $\int f d\mu = \int_0^{+\infty} g(t) dt$。

## 解答

**a)** 若 $f$ 可测，则
\[
D_f=(T\times\{0\})\cup\bigcap_{m\ge1}\;\bigcup_{q\in\mathbb Q_{\ge0}}
\{t:f(t)>q-1/m\}\times[0,q).
\]
对 $x>0$，右边的条件等价于每个 $m$ 均有 $q>x$ 且 $f(t)>q-1/m$，即 $x\le f(t)$。乘积可测性因此给出必要性。也可把严格下图写成可数个可测矩形的并，剩下的有限值图像在每个 $K\times\mathbb R$ 中为零，由 Tonelli 和单点截面的零测度得出。

反之，对任一紧集 $K\subset T$，将 $D_f$ 限制到 $K\times[0,m]$。这一集合可积，故由可积集合的 Fubini 推论，对几乎每个 $0<x<m$，$K\cap\{f\ge x\}$ 可测。用全部整数 $m$ 得到稠密的 $H\subset(0,\infty)$，并取其中一个可数稠密子集。对 $a\ge0$，$\{f>a\}\cap K$ 是 $q\in H,\ q>a$ 所对应 $\{f\ge q\}\cap K$ 的可数并。于是 $f|_K$ 可测。遍历 $K$ 即得结论。

**b)** 第二因子 $\mathbb R$ 在无穷远处可数，Tonelli 给出
\[
(\mu\otimes\nu)(D_f)=\int_T \nu([0,f(t)])\,d\mu(t)=\int_T f\,d\mu .
\]
此处的非负积分包括无穷值，故两边有限同时发生，结合 **a)** 即得可积性的等价。在有限时交换积分次序得
\[
\int_T f\,d\mu=\int_0^\infty\mu(\{t:f(t)\ge x\})\,dx.
\]
分层函数式中应取 $f^{-1}([x,+\infty])$。若 $x>0$，其值至多 $x^{-1}\int f\,d\mu$；$x=0$ 的值可以无穷，不影响积分。

---
