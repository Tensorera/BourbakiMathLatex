## 题面

¶ 设 E 是特征 p > 0 的交换域 K 的一个 p-根式扩张。假设环 $E \otimes_{K} E$ 是诺特的。

a) 证明存在一个整数 $k$，使得 $\mathrm{E} \subset \mathrm{K}^{p^{-k}}$（用反证法推理：构造一个序列 $(x_{n})$（在 $\mathrm{E}$ 中），使得 $(x_{n} \otimes 1 - 1 \otimes x_{n})^{p^{n-1}} \neq 0$ 且 $(x_{n} \otimes 1 - 1 \otimes x_{n})^{p^n} = 0$）。

b) 设 $\mathrm{F} = \mathrm{K}(\mathrm{E}^{p})$，并设 $(x_{i})_{i \in \mathrm{I}}$ 是 E 在 F 上的一个 p-基（V, §13, No. 1, 第 98 页）。令 $y_{i} = x_{i} \otimes 1$ 与 $z_{i} = x_{i} \otimes 1 - 1 \otimes x_{i}$。设 $\Lambda$ 是 $\mathbf{N}^{(I)}$ 的由族 $(\alpha_{i})_{i \in \mathrm{I}}$（满足 $\alpha_{i} < p$，对每个 i）组成的子集。证明元素 $\prod_{i \in I} y_{i}^{\alpha_{i}} z_{i}^{\beta_{i}}$（对 $(\alpha_{i})$ , $(\beta_{i}) \in \Lambda$）构成 F-向量空间 $E \otimes_{F} E$ 的一个基。由此得出 I 是有限的（注意环 $E \otimes_{F} E$ 是诺特的）。

c) 由此得出 E 在 K 上次数有限（利用 V, §13, 第 170 页, 习题 1, b)）。

## 解答

**(a)** 记 $R=E\otimes_K E$。乘法映射 $R\to E$ 的核由各 $x\otimes1-1\otimes x$ 生成，因为模去这些差后，两份 $E$ 的像相同。每个这样的差都幂零，因为 $E/K$ 纯不可分。在交换环中由幂零元生成的理想仍由幂零元组成，所以这个核正是幂零根。因 $R$ 诺特，它由有限个幂零元生成，于是是幂零理想。若 $E/K$ 的纯不可分指数没有上界，对每个 $n$ 可取纯不可分指数恰为 $n$ 的 $x_n$（将指数更大的元素取适当的 $p$ 次幂）。则
$$
(x_n\otimes1-1\otimes x_n)^{p^{n-1}}\ne0,
\qquad
(x_n\otimes1-1\otimes x_n)^{p^n}=0.
$$
前者非零，因为 $x_n^{p^{n-1}}\notin K$，可用 $K$ 线性泛函分离 $1$ 与该元素。这与统一幂零指数矛盾。所以存在题给的 $k$。

**(b)** 因 $x_i$ 为 $p$ 基，$E$ 作为 $F$ 代数由 $X_i$ 生成，关系为 $X_i^p=x_i^p$；其降幂单项式正是定义中的 $F$ 基。于是 $E\otimes_F E$ 由两份变量 $Y_i,W_i$ 生成，关系为 $Y_i^p=W_i^p=x_i^p$。令 $Z_i=Y_i-W_i$，改换变量后关系成为 $Y_i^p=x_i^p,\ Z_i^p=0$。各变量降幂后得到的单项式基恰为题给 $\prod_i y_i^{\alpha_i}z_i^{\beta_i}$，无限变量的情形可在每个有限变量集上验证再取并。

$E\otimes_F E$ 是 $R$ 的商，故诺特。若 $I$ 无限，取互异 $i_1,i_2,\ldots$，由上述基可知 $(z_{i_1},\ldots,z_{i_n})$ 不包含 $z_{i_{n+1}}$，因为其中所有非零单项式含某个已列的 $z$。这样得到严格递增的理想链，矛盾。故 $I$ 有限。

**(c)** 令这些有限的 $p$ 基元素为 $x_1,\ldots,x_r$。有 $E=K(E^p,x_1,\ldots,x_r)$。对此等式逐次取 $p$ 次幂，再代回，可得
$$
E=K(E^{p^k},x_1,\ldots,x_r,x_1^p,\ldots,x_r^p,\ldots,x_1^{p^{k-1}},\ldots,x_r^{p^{k-1}}).
$$
由 (a)，$E^{p^k}\subset K$，所以 $E=K(x_1,\ldots,x_r)$。每个生成元代数，故扩张次数有限。

---
