## 题面

设 $\mathrm{T}, \mathrm{X}, \mathrm{Y}$ 是三个局部紧空间，其中 $\mathrm{Y}$ 具有可数基。设 $\mu$ 是一个测度 $\geqslant 0$，定义在 $\mathrm{T}$ 上；设 $t \mapsto \lambda_t (t \in \mathrm{T})$ 是一个 $\mu$-适宜$^1$ 的测度族，$\geqslant 0$，定义在 $\mathrm{X}$ 上，并令 $\nu = \int \lambda_t d\mu(t)$。设 $x \mapsto \rho_x (x \in \mathrm{X})$ 是一个 $\nu$-适宜的测度族，$\geqslant 0$，定义在 $\mathrm{Y}$ 上。此外，假设还满足下列两个条件之一：a) $\mathrm{X}$ 是无穷远处可数的；

**b)** $\nu$ 是有界的。

在这些条件下，试证存在一个局部 $\mu$-可忽略集 $N'$，使得对每个 $t \notin N'$，族 $x \mapsto \rho_x$ 都是 $\lambda_t$-适宜的；此外，族 $t \mapsto \int \rho_x d\lambda_t(x)$（对 $t \notin N'$ 有定义）是 $\mu$-适宜的，且

$$
\int d \mu (t) \int \rho_ {x} d \lambda_ {t} (x) = \int \rho_ {x} d \nu (x).
$$

（为证 $x \mapsto \rho_x$ 局部几乎处处为标量 $\lambda_t$-可积，可利用 §3 第 1 号的引理 1，在情形 $b$ 中要利用 $\lambda_t$ 局部几乎处处有界这一事实；用同样的方法可证 $t \mapsto \int \rho_x d\lambda_t(x)$ 是标量 $\mu$-可积的；再利用第 5 号的命题 13。）

## 解答

对非负的紧支集连续函数 $g$ 记 $u_g(x)=\rho_x(g)$。第 V 章 §3 的迭代积分定理给出
$$
\int_T\Big(\int_X u_g\,d\lambda_t\Big)d\mu(t)=\int_X u_g\,d\nu,
$$
且内层是局部几乎处处定义的本质积分。情形 a 中，$X$ 上的局部可忽略集可忽略，因而适用于普通可积代表，代表的例外集通过同一公式转移。情形 b 中，对 $1$ 应用非负迭代积分公式得 $\lambda_t(X)<\infty$ 局部几乎处处；此时局部可忽略集对这些 $\lambda_t$ 可忽略，迭代公式适用于本质可积的 $u_g$。

按 §3 引理 1 取一个可数正测试族，使每个 $g\ge0$ 是该族中一列 $g_j$ 的一致极限，且 $g_j$ 和 $g$ 同被族中的某个 $h$ 支配。除去计数个局部可忽略例外后，测试族的所有标量函数均 $\lambda_t$-本质可积。对这样的 $t$，用 $u_h$ 控制 $u_{g_j}$ 及 $u_g$，得到所有测试的标量可积性，其积分给出正 Radon 测度 $R_t$。固定 $g$ 的迭代公式给出 $R_t(g)$ 的本质可积性及积分值。命题 13 应用在 $Y$ 上紧支集连续函数空间的可数可分赋范阶段，分别给出 $x\mapsto\rho_x$ 对 $\lambda_t$ 及 $t\mapsto R_t$ 对 $\mu$ 的淡可测性。于是两层均适宜，在所有 $g$ 上比较即得所求测度恒等式。

---
