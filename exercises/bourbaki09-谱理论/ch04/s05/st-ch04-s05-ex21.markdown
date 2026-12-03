## 题面

除非另有说明，以下的希尔伯特空间均假定为复空间。

我们用 $x$ 表示 $\mathbf{R}$ 的恒等函数。我们用 $\mathcal{M}_{\mathrm{m}}(\mathbf{R})$ 表示由正测度 $\nu$ （在 $\mathbf{R}$ 上）组成的、满足 $x^n \in \mathcal{L}^1(\mathbf{R}, \nu)$ （对每个整数 $n \in \mathbf{N}$ ）的集。 $a)$ 设 $\nu \in \mathcal{M}_{\mathrm{m}}(\mathbf{R})$ ，并令 $\mu_n = \nu(x^n)$ （对所有 $n \in \mathbf{N}$ ）（“测度 $\nu$ 的矩”）。对每个整数 $n \geqslant 0$ 与所有复数 $a_0, \ldots, a_n$ ，我们有

$$
\sum_ {i = 0} ^ {n} \sum_ {j = 0} ^ {n} \overline {{a}} _ {i} a _ {j} \mu_ {i + j} \geqslant 0.\tag{24}
$$

在下文中，我们打算研究问题 $a$ ) 的逆命题（“汉堡矩问题”）。因此，在本习题的其余部分，我们给定一个满足条件 (24) 的实数序列 $\boldsymbol{\mu} = (\mu_n)_{n \geqslant 0}$ 。

**b)** 存在唯一的正半双线性形式 $b_{\mu}$ （在 C[X] 上），使对所有整数 i 与 j 有 $b_{\mu}(X^{i}, X^{j}) = \mu_{i+j}$ 。

我们用 $E_{\mu}$ 表示 C[X] 关于形式 $b_{\mu}$ 的分离完备希尔伯特空间。 c) 线性映射 $u_{\mu}$ （从 C[X] 到 C[X] ，由 $u_{\mu}(P) = XP$ 定义）通过过渡到商，诱导出一个对称部分算子 $u_{\mu}$ ，位于希尔伯特空间 $E_{\mu}$ 上。

**d)** 部分算子 $u_{\mu}$ 有一个自伴扩张。

**e)** 存在测度 $\nu\in\mathcal{M}_{\mathrm{m}}(\mathbf{R})$ 使 $\mu_{n}=\nu(x^{n})$ （对所有 $n\in N$ ）。 f) 半双线性形式 $b_{\mu}$ 是分离的，当且仅当对每个测度 $\nu\in\mathcal{M}_{\mathrm{m}}(\mathbf{R})$ （满足 $\mu_{n}=\nu(x^{n})$ ，对所有 $n\in N$ ），$\nu$ 的支撑都是无穷的。（注意不等式 (24) 的左端等于 $b_{\mu}(p,p)$ ，其中 $p=a_{0}+\cdots+a_{n}X^{n}$ 。）

## 解答

**a)** 若 $p(x)=\sum_{j=0}^n a_jx^j$，则式 (24) 的左端恰为 $\int |p(x)|^2\,d\nu(x)\ge0$。积分有限是由矩假设保证的。

**b)** 在基 $X^n$ 上指定矩阵元唯一决定半双线性形式。具体地，对 $p=\sum p_i X^i,q=\sum q_jX^j$ 令
$$
b_\mu(p,q)=\sum_{i,j}\overline{p_i}q_j\mu_{i+j}.
$$
式 (24) 给出正性，矩阵因 $\mu_n$ 实值而 Hermitian。设 $N=\{p:b_\mu(p,p)=0\}$，半内积 Cauchy–Schwarz 不等式给出 $N=\{p:b_\mu(p,q)=0\ \forall q\}$。先取商再完备即得 $E_\mu$。

**c)** 直接由矩阵元知 $b_\mu(Xp,q)=b_\mu(p,Xq)$。若 $p\in N$，则 $b_\mu(Xp,Xp)=b_\mu(p,X^2p)=0$，故 $Xp\in N$，所以乘 $X$ 在商中良定义。上述等式说明在稠密的多项式商域上它对称。

**d)** 系数取共轭是半范数等距，因各 $\mu_n$ 实而可延拓为 $E_\mu$ 的共轭线性等距对合。它与 $u_\mu$ 交换，也与 $u_\mu^*$ 交换，故交换两个亏空间（$i$ 变号）。两个亏指数相等，所以 $u_\mu$ 有自伴扩张 $v$。零空间情形同样成立。

**e)** 取常多项式 $1$ 的像 $\xi\in E_\mu$，设 $\nu$ 为 $\xi$ 关于 $v$ 的谱测度。多项式域在 $v$ 下稳定，故 $\xi\in\operatorname{dom}v^n$ 且 $v^n\xi=[X^n]$ 对所有 $n$ 成立。于是 $x^{2n}$ 可积，有限测度与 Cauchy–Schwarz 也给出 $|x|^n$ 可积，并有
$$
\int x^n\,d\nu(x)=\langle \xi,v^n\xi\rangle=b_\mu(1,X^n)=\mu_n .
$$
因此 $\nu\in\mathcal M_{\mathrm m}(\mathbb R)$ 并实现给定矩序列。

**f)** 对任何实现矩的 $\nu$，有 $b_\mu(p,p)=\int|p|^2d\nu$，后者为零当且仅当 $p$ 在 $\operatorname{supp}\nu$ 上处处为零：若在某支撑点的值非零，连续性在该点邻域给出严格正的积分。非零复多项式只有有限个实根，因此若 $b_\mu$ 不分离，每个实现测度的支撑都有限。反过来，若有一个实现测度具有有限支撑，取以其支撑点为根的非零多项式即见形式不分离。e) 保证实现测度存在，故所述等价成立。

---
