## 题面

**第 21 题**

第 4 节的约定除非另有说明均有效。

令 g 为李代数，σ 为 g 的自同构。

**(a)** 首先设$\mathbf{K}$代数闭。对任意$\lambda \in \mathbf{K}$，令$\mathrm{L}_{\lambda}$为由$x \in \mathfrak{g}$中被$\sigma - \lambda \mathrm{I}$的幂所湮灭的元素组成的集合；$\mathfrak{g}$是各个$\mathrm{L}_{\lambda}$的直和。证明$[\mathrm{L}_{\lambda}, \mathrm{L}_{\mu}] \subset \mathrm{L}_{\lambda \mu}$。（注意

$$
(\sigma - \lambda \mu \mathrm{I}) ([ x, y ]) = [ (\sigma - \lambda \mathrm{I}) x, \sigma y ] + [ \lambda x, (\sigma - \mu \mathrm{I}) y ].)
$$

**(b)** 对任意域 K，设$\sigma$的任一特征值（在 K 的代数闭扩张中）都不是单位根。证明 g 是幂零的。（将其化归为 K 代数闭的情形。若$\lambda_{1},\ldots,\lambda_{m}$是$\sigma$的不同特征值，则$\lambda_{i}\lambda_{j},\lambda_{i}\lambda_{j}^{2},\lambda_{i}\lambda_{j}^{3},\ldots$不全是特征值，因此$ad_{g}x$对$x\in L_{\lambda_{i}}$是幂零的。使用习题 11，将$ad_{g}x$应用于其中 x 遍历$L_{\lambda_{i}}$的集合。）

**(c)** 对任意域 K，设$\sigma^{q}=I$，其中 q 为素数，且$\sigma$没有特征值等于 1。证明 g 是幂零的。（采用 (b) 中的方法，注意：若$g\neq\{0\}$，则 q 不等于 K 的特征，并且对$\lambda_{i},\lambda_{j}$中的每一对有序特征值$\sigma$，存在整数 k 使$\lambda_{i}\lambda_{j}^{k}=1$。）

## 解答

**(a)** 广义特征空间给出所述直和。括号是 $\sigma\otimes\sigma$ 到 $\sigma$ 的交织映射。在 $L_\lambda\otimes L_\mu$ 上写 $\sigma|_{L_\lambda}=\lambda I+N,\ \sigma|_{L_\mu}=\mu I+P$。于是 $\sigma\otimes\sigma-\lambda\mu I$ 是 $\lambda I\otimes P,\ \mu N\otimes I,\ N\otimes P$ 之和，这些算子可交换且幂零，所以和幂零。取括号后即得包含式。

**(b)** 扩域与下中心列交换且忠实，故可在代数闭包中证。若 $x\in L_\lambda$，则 $(\operatorname{ad}x)^kL_\mu\subseteq L_{\lambda^k\mu}$。当 $\lambda$ 非单位根时，$\lambda^k\mu$ 互不相同，故此序列在某一步离开有限特征值集合。对各 $\mu$ 取共同上界，得 $\operatorname{ad}x$ 幂零。所有这种齐次元素的伴随像关于交换子封闭，由第 11 题（取 $\gamma=-1$），它们生成的结合子环幂零。因此它们的线性张成中的算子也幂零，Engel 定理给出结论。

**(c)** 若 $\operatorname{char}K=q$，则 $T^q-1=(T-1)^q$，从无本征值 $1$ 知 $\mathfrak g=0$。否则每个出现的特征值均为非 $1$ 的 $q$ 次根，且 $q$ 为素数，故 $\lambda$ 生成所有 $q$ 次根。对任意 $\mu$，某个 $k\ge1$ 满足 $\lambda^k\mu=1$，对应广义特征空间为零。其余推理同（b）。

---
