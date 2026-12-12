## 题面

**a)** 设 $I = [0,1]$ 。设 $f$ 是一个连续函数 $\geqslant 0$ （在 $\mathbf{R}$ 上），其支集包含在 $[-1,0]$ 中。证明函数 $\pmb{\gamma}(s)f|I$ （ $s \in I$ ）所成的集合在 $\mathcal{K}(I)$ 中有无穷秩。

**b)** 设 $f_1, \ldots, f_n$ 属于 $\mathcal{K}(\mathbf{R})$ 。设 $M$ 为这样的测度 $\mu \in \mathcal{M}(I)$ 所成的集合：$\mu(f_1) = \ldots = \mu(f_n) = 0$ 。证明函数 $y \mapsto \int f(x + y) d\mu(x)$ （ $y \in I$ ）（其中 $\mu$ 取遍 $M$ ）所成的集合在 $\mathcal{K}(I)$ 中有无穷秩。（利用 $a$ ）。

**c)** 设 $g_1, \ldots, g_p$ 属于 $\mathcal{K}(\mathbf{R})$ 。由 $b$ 推出，存在 $\mu \in \mathbb{M}$ 与 $\nu \in \mathcal{M}(\mathrm{I})$ 使得 $\nu(g_1) = \ldots = \nu(g_p) = 0$ ，$(\nu * \mu)(f) \neq 0$ 。

**d)** 由 c) 推出，映射 $(\mu,\nu)\mapsto\nu*\mu$ （$\mathcal{M}(\mathbf{T})\times\mathcal{M}(\mathbf{T})$ 到 $\mathcal{M}(\mathbf{T})$ 中的）不是淡连续的。

## 解答

题设需补 $f\ne0$。此外 **b)**、**c)** 中的 $f(x+y)$ 对 $x,y\in I$ 恒为零（在零点也由连续性得 $f(0)=0$）。因此 **b)**、**c)** 按字面不成立；应将测试函数改为 $f(y-x)$，即在卷积中反演第一个因子。下面证明 **a)**、此修正版及 **d)**。

**a)** 令 $a=\max\operatorname{supp} f\in(-1,0]$。取任意多个相异的 $s$ 满足 $-a<s<1$。函数 $y\mapsto f(y-s)$ 在 $I$ 中的支集右端点恰是 $a+s$。给定有限线性关系，在最靠右的端点附近选点，使该函数非零但其余各项全零，得其系数为零。往左逐次得到所有系数为零，故秩无穷。

**b)** 定义 $T\mu(y)=\int f(y-x)\,d\mu(x)$。点质量的像就是 **a)** 的函数族，故 $T$ 像无限维。$M$ 在 $\mathcal M(I)$ 中的余维至多为 $n$，故 $T(M)$ 仍无限维。

**c)** 选 $\mu\in M$ 使 $T\mu$ 不在 $g_1|_I,\dots,g_p|_I$ 的线性张成中；由 Hahn–Banach 与 Riesz 表示，存在测度 $\nu$ 消灭这些测试而 $\nu(T\mu)\ne0$。于是 $(\nu*\check\mu)(f)\ne0$。

**d)** 可用长为 $4$ 的圆周模型 $\mathbb R/4\mathbb Z$。把 $I$、$-I$ 嵌入圆周，并将 $f$ 在 $[-1,1]$ 上的值按零延拓为连续圆周函数 $F$。若卷积在 $(0,0)$ 淡连续，则存在两个各由有限个测试函数刻画的单位邻域，使二者乘积在 $F$ 上的评价绝对值小于 $1$。把第一组测试限制到 $I$，把第二组沿 $x\mapsto-x$ 限制到 $I$；这些限制是 $C(I)$ 中的函数，可连续延拓成实线上的紧支承函数。由 **c)**，有 $\nu,\check\mu$ 分别消灭两组测试却有非零卷积评价。任意数乘仍在两邻域中，从而矛盾。

---
