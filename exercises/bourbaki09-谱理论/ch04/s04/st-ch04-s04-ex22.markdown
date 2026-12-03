## 题面

除非另有说明，以下巴拿赫空间与希尔伯特空间均假定为复空间。

我们沿用上一习题的记号。

**a)** 存在函数 $f_{1}$ 与 $f_{2}$ 属于 $\mathcal{C}^{2}([a,b])$ ，满足 $-f_{i}^{\prime\prime} + qf_{i} = 0$ 且

$$
\begin{array}{c c} f _ {1} (0) = 0, & f _ {1} ^ {\prime} (0) = 1 \\ f _ {2} (1) = 0, & f _ {2} ^ {\prime} (1) = - 1. \end{array}
$$

这些函数是这些方程的唯一解，且函数 $w = f_{1}f_{2}' - f_{1}'f_{2}$ 是常数。

**b)** 设 $g \in \mathcal{C}([0,1])$ 。存在唯一的函数 $\varphi \in \mathcal{C}^2([0,1])$ 满足

$$
- \varphi^ {\prime \prime} + q \varphi = g,
$$

并且我们有 $\varphi = c_{1}f_{1} + c_{2}f_{2}$ ，其中

$$
c _ {1} (x) = - \frac {1}{w} \int_ {x} ^ {1} g (y) f _ {2} (y) d \mu (y), \qquad c _ {2} (x) = - \frac {1}{w} \int_ {0} ^ {x} g (y) f _ {1} (y) d \mu (y)
$$

对所有 $x \in [0,1]$ 成立。

**c)** 部分算子 $\mathrm{SL}_q$ 是满射的；其逆是映射 $g\mapsto \varphi$ ，且存在函数 $\mathrm{G}\in \mathcal{C}([0,1]^2)$ 使得

$$
\mathrm{SL} _ {q} ^ {- 1} (g) (x) = \int_ {0} ^ {1} \mathrm{G} (x, y) g (y) d \mu (y)
$$

对所有 $g \in \mathcal{C}([0,1])$ 与几乎所有 $x \in [0,1]$ 成立。我们有 $G(x,y) = G(y,x)$ 对所有 $(x,y) \in [0,1]^2$ 成立。

$d)$ 算子 $\mathrm{SL}_q^{-1}$ 在 $\mathrm{L}^2 ([0,1],\mu)$ 上是紧的且单射的。

**e)** 诸函数 $(\varphi_{n})$ 构成 $\mathrm{L}^{2}([0,1])$ 的一个标准正交基，且 $SL_{q}$ 的谱与其特征值之集重合。

## 解答

**(a)** 这里 $q$ 定义在 $[0,1]$，所以将题中的 $[a,b]$ 取作该区间。由二阶线性方程的初值唯一性获得两个解。其 Wronskian 的导数是 $f_1 f_2''-f_1'' f_2=0$，故 $w$ 为常数。并且 $w=w(1)=-f_1(1)<0$：$f_1$ 从 $0$ 以导数 $1$ 出发，在保持为正的区间满足 $f_1''=q f_1\ge0$，所以导数至少为 $1$，不可能回到零。

**(b)** 唯一性需包括 Dirichlet 条件 $\varphi(0)=\varphi(1)=0$；没有端点条件可加上任意齐次解。所给 $c_1,c_2$ 使 $\varphi$ 满足这两个条件。直接求导，
$$
c_1' f_1+c_2' f_2=0,\qquad
c_1' f_1'+c_2' f_2'=\frac{g}{w}(f_2 f_1'-f_1 f_2')=-g.
$$
用 $f_i''=qf_i$ 得 $-\varphi''+q\varphi=g$。若两解同有端点零，则其差 $h$ 满足齐次方程。分部积分给 $\|h'\|_2^2+\int q|h|^2=0$，所以 $h=0$。

**(c)** 上一式写成 Green 核就是
$$
G(x,y)=-\frac1w f_1(\min(x,y))f_2(\max(x,y)).
$$
因此 $G$ 连续且对称。由 Cauchy–Schwarz，该核定义 $L^2\to L^2$ 的有界算子 $K$。在连续 $g$ 上 (b) 已给 $SL_qK g=g$，而 $K g$ 属于闭区间 $C^2$ 且端点零。对一般 $g\in L^2$ 取连续 $g_j\to g$，则 $K g_j\to K g$。闭性给出 $K g\in\operatorname{dom}SL_q$ 且 $SL_q K g=g$，所以满射。又由第 20 题的能量下界 $SL_q\ge\pi^2I$，算子单射。因此 $K=SL_q^{-1}$。

**(d)** 连续核属于 $L^2([0,1]^2)$，所以 $K$ 是 Hilbert–Schmidt 算子，从而紧。它是逆，故单射，也可从 $SL_qK=I$ 直接看出。

**(e)** $K$ 紧且自伴（核实值并对称），核为零，故其非零特征向量组成正交完备系。$K$ 的非零特征值 $\mu$ 与 $SL_q$ 的特征值 $\lambda=\mu^{-1}$ 对应同一个特征空间。由第 20 题这些空间均为一维，故 $\varphi_n$ 构成正交完备系。按第 21 题的导数归一化，$\varphi_n$ 未必为单位向量，例如 $q=0$ 时 $\|\varphi_n\|_2=\pi(n+1)/\sqrt2$；取 $\varphi_n/\|\varphi_n\|_2$ 才得到标准正交基。

在该基下，$SL_q=K^{-1}$ 以 $\lambda_n\to\infty$ 作对角乘子，定义域为使加权系数平方可和的向量。若 $\lambda$ 不等于任何 $\lambda_n$，则 $\inf_n|\lambda-\lambda_n|>0$ 且 $\lambda_n/(\lambda-\lambda_n)$ 有界，故坐标乘以 $(\lambda-\lambda_n)^{-1}$ 给出定义于整个 $L^2$ 的有界逆。由此谱恰为其特征值之集。

---
