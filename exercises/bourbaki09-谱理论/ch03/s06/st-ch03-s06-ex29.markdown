## 题面

我们沿用前一习题的记号；特别地，假设 C 的内部非空。我们假设 u 是线性映射，且条件 (i)、(ii)、(iii) 成立。

**a)** 若 u 是 E 的紧自同态，则条件 (iv) 与 (v) 成立。

我们假设条件 (iv) 与 (vi) 成立。设 $(\lambda_{\mathrm{m}}, x_{\mathrm{m}})$ 是由前一习题给出的。

**b)** 对每个 $\lambda \in \mathbf{R}_{+}$ （满足 $\lambda < \lambda_{\mathrm{m}}$ ），自同态 $1_{\mathrm{E}} - \lambda u$ 是可逆的。（首先证明 $1_{\mathrm{E}} - \lambda u$ 通过过渡到子空间在 $\mathring{\mathrm{C}}$ 上诱导一个双射，参见前一习题的问题 $a$ ) 与 $f$ )；然后推出

$1_{E} - \lambda u$ 是满射，然后通过把 $x_{1} - x_{2}$ 写成 $1_{E} - \lambda u$ 的核中元素（其中 $x_{i} \in \mathring{C}$ ）并验证存在 $z \in E$ 使 $x_{1} + z - \lambda u(x_{1} + z) \in \mathring{C}$ ，推出它是单射。

**c)** 设 E 中的 y 满足 $y = \lambda_{\mathrm{m}} u(y)$ 。则 $y \in C$ 。（存在 c 使 $cx_{m} + y \succ_{C} 0$ ；利用前一习题的 (e) 部分得出结论。）

$d)$ 设 $\mathrm{C}^{\circ}\subset\mathrm{E}^{\prime}$ 是 C 的极集。对每个 $x\in\mathring{\mathrm{C}}$ 与每个 $\xi\in\mathrm{C}^{\circ}-\{0\}$ ，有 $\langle x,\xi\rangle>0$ 。

**e)** C 的极集 C° 在 $^{t}u\colon E'\to E'$ 下不变；对每个 $\lambda\in R_{+}$ （满足 $\lambda<\lambda_{m}$ ），自同态 $1_{E'}-\lambda^{t}u$ （$E'$ 的）是一个同构。

## 解答

a) 对紧线性 $u$，取连续半范数 $p$ 使 $u$ 将 $p$-单位球送入相对紧集，因而 (v) 成立。对 (iv) 中单调迭代，设 $0\le x_n\le y$；递减情形可用首项作 $y$。若 $p(x_n)$ 无界，就在取到新峰值且 $p(x_n)\to\infty$ 的指标上，令 $z_n=x_n/p(x_n)$。迭代式给 $z_n=\lambda u(x_{n-1}/p(x_n))+f/p(x_n)$，前一个输入的半范数至多一。因此 $z_n$ 有收敛子列，其极限 $p$ 值为一，但 $0\le z_n\le y/p(x_n)$ 使极限属于 $C\cap(-C)=\{0\}$，矛盾。故 $p(x_n)$ 有界，由迭代式和紧性，$(x_n)$ 相对紧。单调序列的两个聚点因闭序关系而互相支配（任取某个序列项后用后续子列逼近），故在尖锥下只有一个聚点，因而收敛。

b) 对每个内点 $f$，由习题 26，$0\le\lambda<\lambda_m$ 时方程 $L_\lambda x=f$ 有唯一内点解。任意向量可写成两个内点之差（取一内点的足够大倍数），故线性 $L_\lambda$ 满射。若 $w$ 在核，给一个内点解 $x$，则 $x+tw$ 在小 $t$ 时仍在内部且给同一右端，故 $w=0$。开映射定理给连续逆。这里用习题 26 的结论，无需过强的 (vi)。

c) 对临界特征向量 $y$，取 $c$ 大，使 $cx_m+y$ 是正内点；它仍是特征向量。由线性情形的习题 28 e)，它与 $x_m$ 成比例，故整个实特征空间为 $\mathbb Rx_m$。题给 $y\in C$ 按字面不成立，因为 $y=-x_m$ 即反例。所需结论是 $y$ 或 $-y$ 在 $C$。

d) 按正对偶锥约定 $\xi(C)\ge0$。若 $x$ 是内点且 $\xi(x)=0$，对任意 $z$，小 $\epsilon>0$ 时 $x\pm\epsilon z\in C$，故 $\xi(z)=0$。这使 $\xi=0$，矛盾。e) $u(C)\subset C$ 给转置保持正对偶锥；转置 b) 的连续逆即得所给同构。

---
