## 题面

令 G 为拓扑群。若存在一个线性泛函 $\lambda\colon\mathcal{C}_{b}(\mathrm{G};\mathbf{R})\to\mathbf{R}$，使得

**(i)** 若 $f \geqslant 0$，则 $\lambda(f) \geqslant 0$。

**(ii)** 有 $\lambda(1)=1$。

**(iii)** 对每个 $g \in \mathbf{G}$ 及每个 $f \in \mathcal{C}_b(\mathbf{G};\mathbf{R})$，有 $\lambda(\boldsymbol{\gamma}(g)f) = \lambda(\boldsymbol{\delta}(g)f)$，其中

$$
\boldsymbol {\gamma} (g) f (x) = f \left(g ^ {- 1} x\right), \quad \boldsymbol {\delta} (g) f (x) = f (x g).
$$

若 G 是离散群，此定义与 EVT, IV, 第 73 页习题 4 中的定义一致。

**a)** 拓扑群 G 可和，当且仅当对于每个整数 $n \in N$、每个有限族 $(f_i)_{1 \leqslant i \leqslant n}$（属于 $\mathcal{C}_b(\mathbf{G}; \mathbf{R})$）、G 中的两个族 $(g_i)_{1 \leqslant i \leqslant n}$ 和 $(h_i)_{1 \leqslant i \leqslant n}$ 以及每个实数 a，条件

$$
\sum_ {i = 1} ^ {n} (f _ {i} (x) - f _ {i} (g _ {i} x h _ {i})) \geqslant a
$$

对所有 $x \in G$ 成立都蕴含 $a \leqslant 0$。（为证明该条件充分，考虑形如

$$
x \mapsto \sum_ {i = 1} ^ {n} (f _ {i} (x) - f _ {i} (g _ {i} x h _ {i}))
$$

的函数所成的集合，并应用 Hahn--Banach 定理。）

**b)** 每个紧拓扑群都是可和的，每个阿贝尔拓扑群也都是可和的。

**c)** 令 G 为非交换自由群。离散群 G 不是可和的。

**d)** 对每个希尔伯特空间 E 及 G 在 E 中的每个连续有界表示，E 上都存在一个希尔伯特范数 q，使得 G 在赋予 q 的希尔伯特空间 E 中的表示是酉的。

## 解答

先说明题面 (iii) 等价于存在一个同时左、右不变的均值，尽管它没有直接要求这个更强的性质。将 (iii) 中的 $f$ 换成 $x\mapsto f(xg^{-1})$，可见给定均值对点变换 $\Theta_g:x\mapsto gxg$ 不变。$\Theta_a\Theta_b\Theta_{ab}^{-1}$ 是右乘 $b^{-1}a^{-1}ba$，$\Theta_a\Theta_b\Theta_{ba}^{-1}$ 是左乘 $aba^{-1}b^{-1}$。所以均值对交换子群 $N=[G,G]$ 的左右平移都不变。

所有对 $N$ 的左右平移不变的正归一化均值构成非空弱星紧凸集。$N$ 正规，因此 $G$ 的左右平移保持此集合；其作用通过交换群 $G/N$ 的左右平移而两两交换。这样的交换作用有共同不动点。具体地，对任意有限个交换作用作迭代 Cesàro 平均，每个作用的平均误差在对偶范数中至多 $2/m$；取弱星聚点，得到对这有限批作用共同不变的均值，再由紧性和有限交性质得到对所有作用不变的均值。反过来双侧不变立即推出 (iii)。

**(a)** 有双侧不变均值时，对题给不等式应用它，左侧各差的均值为零，故 $a\le0$。反之，令 $D$ 为这些有限差和构成的子空间。条件说明每个 $F\in D$ 满足 $\inf F\le0\le\sup F$，故 $D$ 不含非零常值函数。公式 $\lambda_0(c+F)=c$ 给出 $\mathbb R1+D$ 上范数为 $1$ 的线性泛函，因为 $|c|\le\|c+F\|_\infty$。由 Hahn–Banach 延拓且范数仍为 $1$。若 $0\le f\le1$，则 $|\lambda(1-f)|\le1$，所以 $\lambda(f)\ge0$；缩放得到任意非负函数的情形。由于 $\lambda$ 消去 $D$，它双侧不变。

**(b)** 紧群的归一化 Haar 测度双侧不变，积分给出均值（右平移保持总质量，故保持归一化左 Haar 测度）。若 $G$ 交换，其左右平移在所有均值的弱星紧凸集上两两交换，用开头的有限批平均法即可。

**(c)** 在自由基中取两个不同的生成元 $a,b$。设 $X_c$ 为约化字首字母是 $c$ 的集合（$c=a,a^{-1},b,b^{-1}$）。有不交分解 $G=X_a\sqcup aX_{a^{-1}}$，因为左乘 $a$ 消去第二集合的首字母后恰得到所有不以 $a$ 起首的字，包含单位元。对 $b$ 也有同一分解。若存在左不变均值，由两式分别得到 $m(X_a)+m(X_{a^{-1}})=1$ 与 $m(X_b)+m(X_{b^{-1}})=1$，其中 $m(X)=\lambda(1_X)$。但四集合互不相交，故四个数之和至多为 $1$，矛盾。

**(d)** 这里需假设 $G$ 可和。令 $m$ 为双侧不变均值，对复值函数延拓为其复线性形式。设 $\|\pi(g)\|\le M$ 对所有 $g$，定义
$$
(x,y)_q=m\bigl(g\mapsto\langle\pi(g)x,\pi(g)y\rangle\bigr).
$$
若空间为实，只需原实均值。函数连续有界。由 $\|\pi(g)^{-1}\|\le M$ 得 $M^{-2}\|x\|^2\le(x,x)_q\le M^2\|x\|^2$，故这是完备且等价的希尔伯特内积。右平移不变性给出 $(\pi(h)x,\pi(h)y)_q=(x,y)_q$。对任意拓扑群则不能保证这一结论，非交换自由群已有一致有界但不能等价酉化的表示。[Pytlik–Szwarc, *An analytic family of uniformly bounded representations of free groups*](https://archive.ymsc.tsinghua.edu.cn/pacm_download/117/6394-11511_2006_Article_BF02392596.pdf)。

---
