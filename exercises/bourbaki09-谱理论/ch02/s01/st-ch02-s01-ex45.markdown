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

对每个实数 $h > 0$，设 $\Delta_h$ 是 $\mathbf{R}$ 上满足下述条件的连续函数：$\Delta_h(t) = 0$（当 $|t| > h$ 时），且 $\Delta_h(t) = 1 - |t| / h$（对 $t \in [-h, h]$）。

**a)** $\mathcal{C}([0,1])$ 中由函数 $f_{0}=1$、$f_{1}:t\mapsto t$ 以及诸函数

$$
f _ {k, l} \colon t \mapsto \Delta_ {2 ^ {- k}} \left(t - \frac {2 l + 1}{2 ^ {k}}\right)
$$

（对 $k \geqslant 1$ 与 $0 \leqslant l < 2^{k-1}$）是 Banach 空间 $\mathcal{C}([0,1])$ 的一个 Banach 基（参看 EVT，IV，第 70 页，习题 14）。更精确地，对每个 $f \in \mathcal{C}([0,1])$，有

$$
\begin{array}{l} f = f (0) f _ {0} + (f (1) - f (0)) f _ {1} + \\ \sum_ {k \geqslant 1} \sum_ {0 \leqslant l <   2 ^ {k - 1}} \left(f \left(\frac {2 l + 1}{2 ^ {k}}\right) - \frac {1}{2} \left(f \left(\frac {l}{2 ^ {k - 1}}\right) + f \left(\frac {l + 1}{2 ^ {k - 1}}\right)\right)\right) f _ {k, l} \end{array}
$$

在 $\mathcal{C}([0,1])$ 中。

**b)** 函数族 $t \mapsto e^{2i\pi ht}$（对 $h \in Z$）不是由函数 $f \in \mathcal{C}([0,1])$（满足 $f(0) = f(1)$）所组成的空间的 Schauder 基。

## 解答

**(a)** 记 $P_k f$ 为 $f$ 在网格 $j/2^k$ 上的分段线性插值，$P_0 f=f(0)+(f(1)-f(0))t$。由一致连续性，$\|P_k f-f\|_\infty\le\omega_f(2^{-k})\to0$。$P_k f-P_{k-1}f$ 在旧节点消失，在第 $l$ 个新节点的值恰为题式括号中的系数，所以它是对应帽函数的线性组合。对 $k$ 求和得到公式。同层帽函数的内部支集互不相交，且每个系数绝对值至多 $\omega_f(2^{-k})$，故按层依次排列并在层内任意排序时，即使只取完某层的一部分也一致收敛。唯一性由各级新旧节点的函数值逐层确定，且系数泛函都是连续的，所以得到 Schauder 基。

**(b)** 若按对称频率取部分和，投影为与 Dirichlet 核 $D_N$ 作卷积，在 $C(\mathbb T)$ 上算子范数为 $\|D_N\|_1$。上界为积分不等式，反向用连续函数逼近核的相位因子。由
$$
D_N(t)=\frac{\sin((2N+1)\pi t)}{\sin(\pi t)}
$$
可知该范数至少按 $\log N$ 增长，例如在 $(0,1/4)$ 上对分子每段振荡中其绝对值至少为 $1/2$ 的部分积分。故一致有界原理排除此顺序下的基。更一般地，若任意枚举全部特征标成为 Schauder 基，由逐个 Fourier 系数的连续性，部分和必为对应频率集合 $F_N$ 的 Fourier 投影。其算子范数是 $\|\sum_{n\in F_N}e_n\|_1$，由 Littlewood 指数和定理至少为 $c\log N$，故任意枚举都不行。[McGehee、Pigno 和 Smith 的定理](https://annals.math.princeton.edu/1981/113-3/p09)

---
