## 题面

设 V 是域 K 上的一个二维向量空间，而 a, b, c, d 是射影直线 $\mathbf{P}(\mathbf{V})$ 上的四个不同点。四元组 $(a, b, c, d)$ 的交比（记作 $\begin{bmatrix} a & b \\ d & c \end{bmatrix}$ ）是使下述条件成立的元素 $\xi \in \mathbf{K}$ 所成的集：存在两个向量 $u, v$ （在 $\mathbf{V}$ 中），对它们（用第 6 节的记号）有 $a = \pi(u)$ , $b = \pi(v)$ , $c = \pi(u + v)$ , $d = \pi(u + \xi v)$ 。这个定义立即推广到具有射影直线结构的集合（第 11 节）的任意四个不同点的四元组。

(a) 证明 $\begin{bmatrix} a & b \\ d & c \end{bmatrix}$ 是一个元素 $\neq 1$ （属于乘法群 $\mathbf{K}^*$ ）的共轭元素的集；反之，当 $a, b, c$ 是 $\mathbf{P}(V)$ 的不同点而 $\rho$ 是一个元素 $\neq 1$ （属于 $\mathbf{K}^*$ ）的共轭元素的集时，存在一个点 $d \in \mathbf{P}(V)$ 使得 $\begin{bmatrix} a & b \\ d & c \end{bmatrix} = \rho$ 。为使 $d$ 唯一，必要且充分条件是 $\rho$ 由单个点组成。

(b) 证明

$$
\left[ \begin{array}{c c} a & b \\ c & d \end{array} \right] = \left[ \begin{array}{c c} b & a \\ d & c \end{array} \right] = \left[ \begin{array}{c c} a & b \\ d & c \end{array} \right] ^ {- 1}
$$

和

$$
\left[ \begin{array}{c c} d & a \\ c & b \end{array} \right] = 1 - \left[ \begin{array}{c c} a & b \\ d & c \end{array} \right]
$$

（用 $\rho^{-1}$ （相应地， $1 - \rho$ ）记共轭元素的集 $\lambda \xi^{-1} \lambda^{-1} = (\lambda \xi \lambda^{-1})^{-1}$ （相应地， $1 - \lambda \xi \lambda^{-1} = \lambda (1 - \xi) \lambda^{-1}$ ），其中 $\xi$ 是 $\rho$ 的一个元素）。

(c) 设 $(a, b, c, d)$ , $(a', b', c', d')$ 是 $\mathbf{P}(\mathbf{V})$ 的两组由不同点组成的四元组。为使存在 V 到自身的一个双射半线性映射，使得在过渡到商时得到的 $\mathbf{P}(\mathbf{V})$ 到自身的双射映射 f 满足条件 $f(a) = a'$ , $f(b) = b'$ , $f(c) = c'$ , $f(d) = d'$ ，必要且充分条件是存在 K 的一个自同构 $\sigma$ 使得

$$
\left[ \begin{array}{c c} a ^ {\prime} & b ^ {\prime} \\ d ^ {\prime} & c ^ {\prime} \end{array} \right] = \left[ \begin{array}{c c} a & b \\ d & c \end{array} \right] ^ {\sigma}.
$$

为使存在射影群 PGL(V) 的一个变换 f 满足上述条件，必要且充分条件是

$$
\left[ \begin{array}{c c} a ^ {\prime} & b ^ {\prime} \\ d ^ {\prime} & c ^ {\prime} \end{array} \right] = \left[ \begin{array}{c c} a & b \\ d & c \end{array} \right].
$$

## 解答

**(a)** 从 $a,b$ 选一组代表基，再把 $c$ 的两个非零坐标分别吸收到其中，便可写成 $a=\pi(u),b=\pi(v),c=\pi(u+v)$。所有这样的基恰由同时把 $u,v$ 左乘同一 $\lambda\in K^\ast$ 得到。给定此基，$d$ 唯一写成 $\pi(u+\xi v)$，且 $\xi\ne0,1$，因为四点不同。更换基后，$\xi$ 变为 $\lambda\xi\lambda^{-1}$。所以交比正是该共轭类。反过来，任取指定共轭类内的 $\xi$，由固定基构造 $\pi(u+\xi v)$ 即可。各不同的 $\xi$ 给出不同点，因此 $d$ 唯一当且仅当该类只有一个元素。

**(b)** 以 $(u,\xi v)$ 为新基，第三点变成原来的 $d$，第四点 $c$ 的参数为 $\xi^{-1}$。若交换 $a,b$，则改用 $(v,u)$，原来的 $d$ 可写成 $\pi(v+\xi^{-1}u)$，也得逆。最后，对按 $(d,a,b,c)$ 排列的四点，可用基 $(u+\xi v,-u)$，其和代表 $b$。当新参数为 $1-\xi$ 时，第四点由

$$
(u+\xi v)+(1-\xi)(-u)=\xi(u+v)
$$

代表，正是 $c$。取各参数的共轭类，便得到题中的三式。

**(c)** 半线性变换若对应 $\sigma$，会把上述表达中的 $\xi$ 代以 $\sigma(\xi)$，所以条件必要。反过来，在各两点中选基并按第三点归一化。由交比条件，可同时缩放目标基的两个代表，使第四点的参数恰为 $\sigma(\xi)$。逐基元对应并逐坐标施加 $\sigma$，就得到所需的双射半线性映射。其对应自同构取恒等时，正是射影群的情形。

---
