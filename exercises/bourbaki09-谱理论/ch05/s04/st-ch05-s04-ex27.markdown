## 题面

我们继续沿用上一习题的记号。假设 (G, K) 是盖尔范德对。

我们称 $\varphi\in\mathcal{H}(\mathrm{G},\mathrm{K})$ 是 K-球函数，如果映射

$$
f \mapsto \int_ {\mathrm{G}} f \check {\varphi} d \nu
$$

是代数 $\mathcal{H}(\mathrm{G},\mathrm{K})$ 的一个非零特征标。

**a)** 设 $\varphi \in \mathcal{H}(\mathrm{G},\mathrm{K})$ 。证明下列条件等价：

**(i)** 函数 $\varphi$ 是 K-球函数；

**(ii)** 对所有 $x$ 与 $y$ （属于 $\mathrm{G}$ ），我们有

$$
\int_ {\mathrm{K}} \varphi (x k y) d \mu (k) = \varphi (x) \varphi (y);
$$

**(iii)** 有 $\varphi(e)=1$ ，且对每个函数 $\psi\in\mathcal{H}(\mathrm{G},\mathrm{K})$ ，存在 $c\in\mathbf{C}$ 使得 $\psi*\varphi=c\varphi$ 。

**b)** 我们用 $\mathcal{H}^1 (\mathrm{G},\mathrm{K})$ 表示由 $f\in \mathrm{L}^1 (\mathrm{G})$ （满足 $\varrho_{\mathrm{G}}(k_1,k_2)f = f$ ，对所有 $(k_{1},k_{2})\in \mathrm{K}\times \mathrm{K}$ ）所成的空间。它是对合巴拿赫代数 $\mathrm{L}^1 (\mathrm{G})$ 的一个巴拿赫子代数；它是交换的。

**c)** 代数 $\mathcal{H}(\mathrm{G},\mathrm{K})$ 与 $\mathcal{H}^1 (\mathrm{G},\mathrm{K})$ 的一个稠密子代数等同。

**d)** 把 $\varphi \in \mathcal{H}(\mathrm{G},\mathrm{K})$ 对应到线性型

$$
f \mapsto \int_ {\mathrm{G}} f \check {\varphi} d \nu
$$

的映射（在 $\mathcal{H}^{1}(\mathrm{G},\mathrm{K})$ 上）定义了从 G 上有界 K-球函数所成的空间到 $\mathcal{H}^{1}(\mathrm{G},\mathrm{K})$ 的非零特征标所成空间上的一个双射。（注意 $\mathcal{H}^{1}(\mathrm{G},\mathrm{K})$ 的每个特征标都是连续的且范数 $\leqslant 1$ ，参见 I, p. 104 的命题 2。）

## 解答

对于球函数，正确的定义域是所有连续 $K$ 双不变函数，积分测试函数仍取 $\mathcal H(G,K)=C_c(K\backslash G/K)$。球函数本身一般不紧支撑。例如当 $G$ 非紧时，常函数 $1$ 也是球函数。沿用第 25 题，$G$ 幺模，写 $\check\varphi(g)=\varphi(g^{-1})$。

**(a)** 若 (ii) 成立，对 $f\in\mathcal H(G,K)$，在
$(f*\varphi)(x)=\int f(g)\varphi(g^{-1}x)\,d\nu(g)$
中借 $f$ 的右不变性插入 $K$ 平均，得
$$
(f*\varphi)(x)=\left(\int f(g)\varphi(g^{-1})\,d\nu(g)\right)\varphi(x).
$$
对非零 $\varphi$，令 $x=y=e$ 或令其中一个变量为 $e$，可见 $\varphi(e)=1$，故 (iii)。（乘积公式若单独允许零函数，则应额外排除它。）

若 (iii) 成立，取 $x=e$ 得标量正是 $l(f)=\int f\check\varphi$，且可用接近 $K$ 的平均测试函数知 $l$ 不为零。卷积结合律使 $l(f*g)=l(f)l(g)$，故 (i)。

若 (i) 成立，令 $m=\mu_K$。对 $g\in G$，可取一网双不变连续紧支撑概率密度弱逼近 $m*\delta_g*m$：先取支撑缩到 $g$ 的概率密度，再作左右平均。对两个这样的网，卷积相应逼近 $m*\delta_x*m*\delta_y*m$，且支撑可留在某固定紧集内，故可对连续 $\check\varphi$ 取极限。于是 $l$ 的乘法性给出
$$
\int_K\varphi(y^{-1}kx^{-1})\,d\mu(k)=\varphi(x^{-1})\varphi(y^{-1}).
$$
交换逆变量便是 (ii)。$l\ne0$ 也排除零函数。

**(b, c)** 第 25 题的平均在 $L^1$ 上具有范数不超过一，且成为到双不变元素的投影。故其像闭，由平均与卷积的关系，它是对合 Banach 子代数。对 $L^1$ 函数用 $C_c$ 逼近，再作平均，即得 (c) 的稠密性。稠密子代数交换，所以闭子代数也交换。

**(d)** 有界球函数给出的泛函在 $L^1$ 上有界，由 (a) 和 (c) 是非零特征标；若两函数给出同一泛函，借平均投影可对所有 $C_c(G)$ 比较，故由连续性两者一致。反过来，设 $\ell$ 是非零特征标。它连续，将 $\ell$ 与平均投影复合，得到 $L^1(G)$ 上的有界泛函，故由某个 $b\in L^\infty(G)$ 表示。取 $h\in\mathcal H(G,K)$ 使 $\ell(h)\ne0$。对 $f\in\mathcal H^1$，由 $\ell(f*h)=\ell(f)\ell(h)$ 及 Fubini，得到代表
$$
b_1(y)=\frac1{\ell(h)}\int h(t)b(yt)\,d\nu(t).
$$
这是连续有界函数，因为将 $y$ 的变化转到 $h$ 的左平移后，在 $L^1$ 范数中连续。再对 $b_1$ 作双平均得到连续有界双不变的代表，且在双不变测试函数上不改变其泛函。取此代表的反演为 $\varphi$，由 (a) 得它为球函数。范数至多一也可由 Banach 代数特征标估计以及平均投影的收缩性得到。

---
