## 题面

**第 18 题** ¶

设 K 为带有赋值 v 的 Hensel 域，k 为 v 的剩余域，并假设 k 的每个有限代数扩张都是 k 上的循环扩张（例如 k 有限时即如此）。令 A 为 v 的环，令 $f \in A[X]$ 为首一多项式，并假设当 $f(\mathbf{X}) = (\mathbf{X} - \alpha_{1}) \ldots (\mathbf{X} - \alpha_{n})$（其中 $\alpha_{i}$ 属于 K 的代数闭包）时，A 中的元素 $D = \prod_{i < j} (\alpha_{i} - \alpha_{j})^{2}$（f 的“判别式”）满足 $v(D) = 0$。令 $\bar{f}_{j} (1 \leqslant j \leqslant s)$ 为 f 在 k$\bar{f}$[X] 中的典范像  的不可约因子，令 $r_{j}$ 为 $\bar{f}_{j}$ 的次数。证明 f 的分裂域在 K 上的 Galois 群（看作 $\alpha_{i}$ 的置换群）由一个置换 $\sigma$ 生成，该置换分解为长度分别为 $r_{1}, r_{2}, \ldots, r_{s}$ 的循环（注意 k 的给定次数扩张除 k-同构外唯一）。推出 D 是 A 中平方的充要条件是 n - s 为偶数（“Stickelberger 定理”；考察 D 在 $\sigma$ 下不变的条件）。

## 解答

延拓赋值到分裂域 $L$。各 $\alpha_i$ 都整数，因 $v(D)=0$，每个差 $\alpha_i-\alpha_j$ 的值为零。于是这些根的剩余类两两不同，恰为 $\bar f$ 的全部根。令 $k'$ 为它们生成的 $k$-域，它是 $\bar f$ 的有限可分分裂域。作用在剩余类上给出
\[
\operatorname{Gal}(L/K)\longrightarrow\operatorname{Gal}(k'/k).
\]
此映射单射，因为保持所有剩余根等价于保持所有根。右端按假设为循环群，故左端循环。Hensel 因式分解将每个 $\bar f_j$ 提升为 $f$ 的首一整系数因子 $f_j$；因其约化不可约，$f_j$ 在 $K$ 上不可约。所以根的轨道恰是这些因子的根集，大小 $r_j$。循环群的生成元在每个轨道上给出一个长为 $r_j$ 的循环。

设 $V=\prod_{i<j}(\alpha_i-\alpha_j)$，则 $V^2=D$，且任一置换作用于 $V$ 时乘上它的符号。若 $\operatorname{char}K\ne2$，$D$ 是 $A$ 中的平方等价于 $V\in K$（$V$ 整数且 $V,-V$ 是所有平方根）。这又等价于生成元的符号为正，即 $\sum_j(r_j-1)=n-s$ 为偶数。若 $\operatorname{char}K=2$，符号在域中总为 $1$，故 $D$ 总是平方。原题末句须排除这一特征；如 $K=\mathbb F_2((T))$、$f=X^2+X+1$，有 $n-s=1$ 而 $D=1$。

---
