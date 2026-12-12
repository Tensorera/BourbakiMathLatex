## 题面

a) 试证：在从 $\mathbf{R}$ 到 $\mathbf{C}$ 的映射所成的向量空间中，形如 $x^n e^{\alpha x}$ （ $n$ 为整数，$\alpha$ 为任意复数）的不同函数构成一个线性无关组（用反证法论证：考虑这些函数之间系数 $\neq 0$ 的个数尽可能少的一个关系式，然后对它求导）。

b) 设 $f(\mathrm{X}_1, \mathrm{X}_2, \ldots, \mathrm{X}_m)$ 是 $m$ 个未定元的多项式（复系数），使得当用函数 $\cos\left(\sum_{k=1}^{n} p_{jk} x_k\right)$ 代换 $\mathrm{X}_j$ （对 $1 \leqslant j \leqslant r$ ），并用函数 $\sin\left(\sum_{k=1}^{n} p_{jk} x_k\right)$ （对 $r + 1 \leqslant j \leqslant m$ ；其中 $p_{jk}$ 为实数，$x_k$ 为实数）时，得到关于 $x_k$ 恒为零的函数；试证：当给 $x_k$ 以任意的复数值时，同一个恒等式仍然成立（利用 $a$ ）。

## 解答

a) 负整数幂在 $x=0$ 无定义；若包含它们，应在 $\mathbb R\setminus\{0\}$（或任一避开零点的开区间）讨论。对任意有限线性关系乘以充分高的 $x$ 次幂，并合并相同的指数，写成 $\sum_\alpha P_\alpha(x)e^{\alpha x}=0$，其中 $P_\alpha$ 是多项式。固定一个 $\alpha_0$，对该式施加
$$
\prod_{\alpha\ne\alpha_0}(D-\alpha)^{1+\deg P_\alpha}.
$$
这杀掉所有别的项。剩下的一项是 $e^{\alpha_0x}$ 乘以 $\prod_{\alpha\ne\alpha_0}(D+\alpha_0-\alpha)^{1+\deg P_\alpha}P_{\alpha_0}$。每个算子 $D+\alpha_0-\alpha$ 都保留非零多项式的次数，并把其首项系数乘以非零数，所以若 $P_{\alpha_0}\ne0$ 不可能得到零。全体系数于是为零。

b) 用指数表达正弦与余弦，并合并相同指数，得到有限和 $\sum_{\beta} c_\beta e^{i\beta\cdot x}$，$\beta$ 为互异的实向量。取实向量 $v$，避开有限多个超平面 $(\beta-\gamma)\cdot v=0$。代入 $x=t v$，$t$ 为实数，指数互异，由 a) 可知所有 $c_\beta=0$。同样的指数展开对所有复变量成立，故复数代入所得函数也恒为零。

---
