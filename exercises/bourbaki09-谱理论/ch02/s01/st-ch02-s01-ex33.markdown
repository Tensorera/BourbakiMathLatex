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

对每个整数 $r \geqslant 1$，我们用 $\mathrm{V}_{r} = \det((x_{i}^{j})_{\substack{1 \leqslant i \leqslant r \\ 0 \leqslant j < r}}) \in \mathbf{Z}[x_{1}, \ldots, x_{r}]$ 表示 Vandermonde 行列式（A，III，第 99 页，例 1）。

**a)** 设 $f_{1}, \ldots, f_{r}$ 是 R 上无穷次可微的函数。对所有实数 $x_{1} < \cdots < x_{r}$，存在实数 $(t_{0}, \ldots, t_{r-1})$（含于 $[x_{1}, x_{r}]$ 中）使得

$$
\det (f_{i}(x_{j})) = \frac{1}{1!2!\cdots(r - 1)!}\mathrm{V}_{r}(x_{1},\ldots ,x_{r})\det ((f_{j}^{(i)}(t_{i}))_{\substack{1\leqslant i\leqslant r\\ 0\leqslant j <   r}})
$$

（参看 FVR，I，第 48 页，习题 11）。

**b)** 设 $r$ 为一个正整数，$m_1, \ldots, m_r$ 为正整数。设

$$
\Delta_ {r} = \det ((x _ {i} ^ {m _ {j}}) _ {1 \leqslant i, j \leqslant r}) \in \mathbf {Z} [ x _ {1}, \dots , x _ {r} ].
$$

多项式 $\Delta_r$ 可被 $V_r$ 整除（在 $\mathbf{Z}[x_1, \ldots, x_r]$ 中）。我们记 $F_r = \Delta_r / V_r$。

**c)** 设 p 是一个素数。假设

$$
0 \leqslant m _ {1} <   m _ {2} <   \dots <   m _ {r} \leqslant p - 1.
$$

设 $\xi_{1},\ldots,\xi_{r}$ 是互不相同的 $p$ 次单位根。我们有

$$
\mathrm{F} _ {r} (\xi_ {1}, \ldots , \xi_ {r}) \neq 0.
$$

（“Chebotarev 定理”；设 $\xi$ 是一个本原的 $p$ 次单位根；我们有 $\mathrm{F}_r(\xi_1, \ldots, \xi_r) = \mathrm{P}(\xi)$，其中由分圆多项式的不可约性，$\mathrm{P} \in \mathbf{Z}[x]$ 的次数为 $\leqslant p - 1$；条件 $\mathrm{F}_r(\xi_1, \ldots, \xi_r) = 0$ 将蕴涵 $\mathrm{F}_r(1, \ldots, 1)$ 被 $p$ 整除；利用 $a$（令 $x_i \to 1$）来证明情况并非如此。）

**d)** 设 G = Z/pZ。对每个从 G 到 C 的函数 $f \neq 0$，我们有

$$
\operatorname{Card} (\operatorname{Supp} (f)) + \operatorname{Card} (\operatorname{Supp} (\widehat {f})) \geqslant p + 1.
$$

**e)** 对 G 的所有非空子集 A 与 B（满足

$$
\operatorname{Card} (\mathrm{A}) + \operatorname{Card} (\mathrm{B}) \geqslant p + 1,
$$

），存在函数 $f \colon \mathbf{G} \to \mathbf{C}$，其支集为 A，且使得 $\widehat{f}$ 的支集是 B。（首先考虑 $\operatorname{Card}(\mathrm{A}) + \operatorname{Card}(\mathrm{B}) = p + 1$ 的情形。）

**f)** 设 A 与 B 是 G 的任意子集。我们有

$$
\operatorname{Card} (\mathrm{A} + \mathrm{B}) \geqslant \inf (\operatorname{Card} (\mathrm{A}) + \operatorname{Card} (\mathrm{B}) - 1, p)
$$

（根据 Cauchy–Davenport 定理；把前一问题应用于 (A, C) 与 (B, D)，其中 C 与 D 是基数分别为 $p + 1 - \text{Card}(A)$ 与 $p + 1 - \text{Card}(B)$ 的子集，且使 $C \cap D$ 具有基数 $\sup(\text{Card}(A) + \text{Card}(B) - p, 1)$。）

$g)$ 设 $(a_{1},\ldots ,a_{2p - 1})$ 是 $\mathbf{F}_p$ 中元素组成的一个族。存在一个子集 $\mathrm{I}\subset \{1,\dots ,2p - 1\}$（其基数为 $p$），使得

$$
\sum_ {i \in \mathrm{I}} a _ {i} = 0.
$$

这一性质对 $F_{p}^{2p-2}$ 中的族一般不成立。（设 $0 \leqslant b_{1} \leqslant \cdots \leqslant b_{2p-1} < p$ 为诸整数，其模 p 的约化构成 $(a_{1}, \ldots, a_{2p-1})$ 的一个排列；直接处理存在 i 使 $a_{i} = a_{i+p-1}$ 的情形，在相反的情形应用前一问题。）

**h)** 设 $k \geqslant 1$ 是一个整数。设 $\nu \geqslant 0$ 是使 $k = p^{\nu}r$ 成立的整数，其中 p 不整除 r。用 $\gamma$ 表示整数

$$
\gamma = \left\{ \begin{array}{l l} \nu + 1 & \text { if } p \geqslant 3 \\ \nu + 2 & \text { otherwise. } \end{array} \right.
$$

若 $\ell \geqslant 4k$ 是一个整数，则存在整数 $(n_1, \ldots, n_\ell)$，使得 $p$ 不整除所有的 $n_i$，并且使得

$$
n _ {1} ^ {k} + \dots + n _ {\ell} ^ {k} \equiv 0 \mathrm{mod.} p ^ {\gamma}.
$$

## 解答

**a)** 假设诸函数实值。转置取值矩阵后用 Newton 差商逐行消元，第 $i$ 行形成在 $x_1,\ldots,x_{i+1}$ 上的 $i$ 阶差商（$i=0,\ldots,r-1$），提取出的行列式因子为 $V_r$。差商等于对 $f_j^{(i)}$ 在 $[x_1,x_r]$ 内的一个固定概率平均除以 $i!$，由差商的单纯形积分公式得。按行的多线性，剩余行列式等于题示实连续行列式在 $r$ 个独立取点上的平均。连续实函数在连通方盒上取到其平均值，遂有共同元组 $(t_i)$。指标为导数阶 $0\le i<r$ 与函数编号 $1\le j\le r$。若允许复值，a) 不能照字面成立，例如 $r=2,f_1=1,f_2=e^{ix}$，非零间距上的差商模严格小于 $1$，而导数模恒为 $1$。

**b)** 交换 $x_i,x_j$ 使行列式变号，当 $x_i=x_j$ 时为零，故被 $x_j-x_i$ 整除。这些因子两两非伴随且为素元，故乘积 $V_r$ 整除。

**c)** 写 $\xi_i=\xi^{a_i}$，其中 $\xi$ 本原。若 $F_r(\xi_1,\ldots,\xi_r)=0$，把 $F_r(X^{a_1},\ldots,X^{a_r})$ 除以 $X^p-1$ 取整系数余式 $P$。由分圆多项式不可约，$P$ 为 $1+\cdots+X^{p-1}$ 的整倍数，故 $p\mid P(1)=F_r(1,\ldots,1)$。由 a) 令 $x_i\to1$，其合流值为
$$
F_r(1,\ldots,1)=\frac{\prod_{i<j}(m_j-m_i)}{\prod_{i=0}^{r-1}i!},
$$
因为导数行给 $m_j$ 的首一等差下降阶乘多项式。分子、分母都不含因子 $p$，矛盾。

**d)** 每个方形 Fourier 子矩阵的行列式是 $\Delta_r(\xi_i)$ 乘非零归一因子，故由 c) 非零。若 $|A|+|\operatorname{supp}\widehat f|\le p$，在 $\widehat f$ 的零点中任选 $|A|$ 个，得到可逆矩阵乘 $f|_A$ 为零，矛盾。

**e)** 设 $a=|A|$、$b=|B|$。若 $a+b=p+1$，限制到 $A$ 的向量满足 $B^c$ 的 $a-1$ 个独立条件，核一维。其任一非零元素由 d) 必有精确的两个支集。一般情形，在这 $a$ 个变量中仅加 $B^c$ 的零条件，得到一个正维核。某个坐标 $x\in A$ 可非零，因为可选含 $x$ 的 $A_0\subset A$，$|A_0|=p+1-b$，并用刚才的等号情形。某个频率 $y\in B$ 可非零，因为可选含 $y$ 的 $B_0\subset B$，$|B_0|=p+1-a$，再用等号情形。因此每项应当非零的条件都只排除一个真超平面；有限个真超平面不能覆盖复线性空间。

**f)** 两集合须非空（若一者空而另一者大小至少 $2$，照字面的下界错误）。按提示取 $C,D$，交大小 $m=\max(a+b-p,1)$，并用 e) 取时域支集为 $A,B$、频域支集为 $C,D$ 的两个函数。卷积的频域支集正是 $C\cap D$，时域支集含于 $A+B$。d) 给 $|A+B|\ge p+1-m=\min(a+b-1,p)$。

**g)** 若有 $p$ 个相同值，直接取这 $p$ 项。否则排序后对 $1\le i\le p-1$，$b_i\ne b_{i+p-1}$，故从 $p-1$ 个双点集合 $\{b_i,b_{i+p-1}\}$ 各选一个，其和取遍 $\mathbf F_p$，由 f) 反复应用。选和为 $-b_{2p-1}$ 的一组，再取末项。长度 $2p-2$ 的反例为 $p-1$ 个 $0$ 及 $p-1$ 个 $1$：任何 $p$ 项含 $1$ 的个数介于 $1$ 和 $p-1$。

**h)** “$p$ 不整除所有 $n_i$”应读为至少一个 $n_i$ 不被 $p$ 整除。若 $p$ 为奇数，置 $d=\gcd(k,p-1)$，令 $A$ 由 $\mathbf F_p$ 的 $k$ 次幂组成，含 $0$，大小 $1+(p-1)/d$。用 f) 重复求和，$dA=\mathbf F_p$。写 $-1$ 为 $d$ 个 $k$ 次幂的和，连同 $1$ 得一组 $d+1$ 个整数幂的和被 $p$ 整除，且至少一个底数为 $1$。将这组重复 $p^\nu$ 次，和就被 $p^{\nu+1}$ 整除，长度 $(d+1)p^\nu\le(k/p^\nu+1)p^\nu\le2k$，用零填至 $\ell$。$p=2$ 时取 $2^{\nu+2}\le4k$ 个 $1$，余项取零。若要求每个底数都与 $p$ 互素，原命题错误，例如 $p=3,k=2,\ell=8$。

---
