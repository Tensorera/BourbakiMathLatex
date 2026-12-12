## 题面

**第 12 题**

第 5 节的约定除非另有说明均有效。

假设 K 代数闭。设 g 为幂零李 K-代数。设 $\rho$ 为 g 在向量空间 V 上的一个有限维表示。对 g 上的每个线性形式 $\lambda$，令 $V^{\lambda}$ 为 V 中由满足如下条件的 $\xi \in V$ 组成的向量子空间：对一切 $x \in g$，当 n 充分大时 $(\rho(x) - \lambda(x)\mathrm{I})^{n}\xi = 0$。

**(a)** 诸 $V^{\lambda}$ 在 $\rho(\mathfrak{g})$ 下稳定，且诸 $V^{\lambda}$ 之和是直和。（使用第 4 节练习 22。）

**(b)** 我们有 $\mathrm{V} = \sum \mathrm{V}^{\lambda}$。（若每个 $\rho(x)$ 都只有一个特征值，则由定理 1 的推论 2 得 $\mathrm{V} = \mathrm{V}^{\lambda_0}$。若 $\rho(x_0)$ 至少有两个不同的特征值，则 $\mathrm{V}$）

是两个在 $\rho(\mathfrak{g})$ 下稳定的非平凡子空间的直和。然后对 V 的维数作归纳。）

## 解答

**(a)** $V^\lambda$ 是各 $\rho(x)$ 的对应广义本征空间的交；每一个这样的广义本征空间由 §4 第 22 题（a）在 $\rho(\mathfrak g)$ 下稳定。对有限个彼此不同的 $\lambda_1,\ldots,\lambda_s$，可选 $x\in\mathfrak g$ 使其值 $\lambda_i(x)$ 两两不同，因为特征零的域无限，有限个真超平面不能覆盖向量空间。于是对应子空间处于 $\rho(x)$ 的不同广义本征分量，故和为直和。

**(b)** 由 §4 第 22 题（b），$V$ 分为有限个稳定分量，使每个分量上每个 $\rho(x)$ 只有一个本征值。若 $F$ 是一个这样的非零分量，其本征值为
$$
\lambda(x)=\frac{\operatorname{Tr}(\rho(x)|_F)}{\dim F},
$$
所以是 $x$ 的线性形式。每个 $\rho(x)|_F-\lambda(x)I$ 幂零，因此 $F\subseteq V^\lambda$。各分量合起来即得所求。

---
