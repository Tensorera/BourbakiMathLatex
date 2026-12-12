## 题面

**第 19 题**

我们沿用习题 16 至 18 的记号；假定子群 H 是主的。给 $\mathrm{X(T)\otimes\mathbf{R}}$（相应地 $\mathrm{X(S)\otimes\mathbf{R}}$）赋以一个在 $\mathrm{W_{G}(T)}$（相应地 $\mathrm{W_{H}(S)}$）下不变的内积。设 $\lambda,\mu$ 是 $B_{H}$ 中的两个根。

**a)** 证明若 $\lambda$ 与 $\mu$ 正交，则集合 $\mathrm{R}(\lambda)$ 与 $\mathrm{R}(\mu)$ 正交。由此推出，若 $\mathrm{G}$ 是概单的，则 $\mathrm{H}$ 也是概单的。

**b)** 以下假定 $n(\lambda, \mu) = -1$。证明存在一个满射 $u: \mathrm{R}(\lambda) \to \mathrm{R}(\mu)$，使得对 $\alpha \in \mathrm{R}(\lambda)$，$u(\alpha)$ 是 $\mathrm{R}(\mu)$ 中与 $\alpha$ 相连（即不正交）的唯一根；我们有 $K_{\mu} = \sum_{\beta \in \mathrm{R}(\mu)} K_{\beta}$，且 $\mathrm{R}(\mu)$ 中的根两两正交（把 $K_{\mu}$ 与 $K_{\lambda}$ 写成诸 $K_{\alpha}$ 的线性组合，然后比较系数）。

**c)** 若 $n(\mu, \lambda) = -1$，则映射 $u$ 是双射，且 $\mathrm{R}(\lambda) \cup \mathrm{R}(\mu)$ 中相连的根对只有诸对 $(\alpha, u(\alpha))$（$\alpha \in \mathrm{R}(\lambda)$）。

**d)** 假定 $n(\mu,\lambda)=-2$；设 $\beta\in\mathrm{R}(\mu)$。证明 $u^{-1}(\beta)$ 含有一个或两个元素；若 $u^{-1}(\beta)=\{\alpha_{1},\alpha_{2}\}$，则根 $\alpha_{i}$（i=1,2）与 $\mathrm{R}(\lambda)$ 中其余的根正交，且与 $\beta$ 等长；若 $u^{-1}(\beta)=\{\alpha\}$ 且 $\|\alpha\|=\|\beta\|$，则 $\alpha$ 与唯一的根 $\alpha^{\prime}\in\mathrm{R}(\lambda)$ 相连，后者与 $\alpha$ 等长，且 $\{\alpha,\alpha^{\prime}\}$ 与 $\mathrm{R}(\lambda)$ 的其余部分正交；若 $u^{-1}(\beta)=\{\alpha\}$ 且 $\|\alpha\|\neq\|\beta\|$，则 $\alpha$ 与 $\mathrm{R}(\lambda)$ 中其余的根正交。

**e)** 类似地讨论 $n(\mu, \lambda) = -3$ 的情形。

## 解答

记 $A=R(\lambda)$、$B=R(\mu)$。由习题 18，二者均是环境简单基的子集。用实结点记号展开
$$
\lambda^\vee=\sum_{\alpha\in A}m_\alpha\alpha^\vee,\qquad
\mu^\vee=\sum_{\beta\in B}p_\beta\beta^\vee.
$$
所有系数均为正整数，且等于各自纤维所诱导根系的 $2\rho^\vee$ 的简单结点系数。

**a)** 对任意 $\alpha\in A$，有
$\sum_{\beta\in B}p_\beta\langle\alpha,\beta^\vee\rangle
=\langle\lambda,\mu^\vee\rangle=0$。
和中每项非正，且 $p_\beta>0$，故各项全为零。因而 $H$ 的不同根系分量的纤维在 $G$ 的简单图中无边相连。若 $G$ 概单，其简单图连通，故 $H$ 只有一个根系分量，又其中心的李代数包含在 $G$ 的中心中，遂 $H$ 概单。

**b)** 若右端为 $-1$，则对每个 $\alpha$，恰有一个 $\beta=u(\alpha)$ 相连，且 $p_\beta=1$、$\langle\alpha,\beta^\vee\rangle=-1$。另一方面，$\langle\beta,\lambda^\vee\rangle=\langle\mu,\lambda^\vee\rangle<0$ 对每个 $\beta\in B$ 成立，故每个 $\beta$ 都有人映到，因而所有 $p_\beta=1$。把等式 $2=\langle\beta,\mu^\vee\rangle$ 用此系数展开，得到同纤维其他根的非正项和为零，故 $B$ 两两正交。

**c)** 对称地应用 b)，得到 $A$ 两两正交，且每个 $\beta$ 也只与一个 $\alpha$ 相连，故 $u$ 是双射。

**d)** 对 $\beta\in B$，令 $r_\alpha=-\langle\beta,\alpha^\vee\rangle$（$\alpha\in u^{-1}(\beta)$）。则
$$
\sum_{\alpha\in u^{-1}(\beta)}m_\alpha r_\alpha=2.
$$
由此所有 $m_\alpha\le2$。一般说，只要纤维内各 $m_\alpha\le3$，其根图分量只能是 $A_1,A_2$，后者是单边。事实上，对任何三点路径，中间点的方程和两个端点的方程给出 $2m_0\ge2+m_1+m_2$、$2m_i\ge2+m_0$，故 $m_0\ge4$。二点若有重边，则两方程之一是 $2m_i\ge2+2m_j$，另一式 $2m_j\ge2+m_i$，从而也有 $m_i\ge4$。$A_1$ 的系数是 $1$，$A_2$ 两系数皆为 $2$。

因此若有两个原像，每个 $m_\alpha=r_\alpha=1$，为孤立顶点且等长。若只有一个等长原像，则 $m_\alpha=2,r_\alpha=1$，来自一个 $A_2$ 分量，给出所列唯一的 $\alpha'$。若只有一个不等长原像，则 $m_\alpha=1,r_\alpha=2$，为孤立顶点且其长度平方是 $\beta$ 的一半。

**e)** 当反向 Cartan 整数为 $-3$ 时，以上和等于 $3$，所以同样只有 $A_1,A_2$ 分量。完整列表由整数 $3$ 的拆分给出：

- 三个原像，均是 $A_1$，都与 $\beta$ 等长。
- 两个原像。一个是与 $\beta$ 等长的 $A_1$。另一个或者是与 $\beta$ 等长的 $A_2$ 端点（$m_\alpha=2,r_\alpha=1$），或者是与 $\beta$ 成双边的较短 $A_1$（$m_\alpha=1,r_\alpha=2$）。
- 一个原像，只能是与 $\beta$ 成三重边的 $A_1$（$m_\alpha=1,r_\alpha=3$）。

在第二项的 $A_2$ 情形，另一端点不在同一个原像中，否则两端点的贡献已超过 $3$。上述长度关系均由 $-\langle\alpha,\beta^\vee\rangle=1$ 与反向整数 $r_\alpha$ 求得。

---
