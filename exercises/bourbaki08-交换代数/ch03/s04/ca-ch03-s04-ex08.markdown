## 题面

**第 8 题**

设 A 为带线性拓扑的交换环。加法群 $A[[X_{1},\ldots,X_{p}]]$ 被识别为乘积群 $A^{N^{p}}$，并赋予乘积拓扑 T。

**(a)** 证明 $\mathcal{T}$ 与 $\mathbf{A}[[\mathbf{X}_1,\dots ,\mathbf{X}_p]]$ 的环结构相容，并且是使映射 $f\mapsto \partial f / \partial \mathbf{X}_i$ 连续的线性拓扑。

**(b)** 对于 $P = \sum_{e} \alpha_{e,P} X^{e}$ 的每个元素 $A[[X_{1}, \ldots, X_{p}]]$（第 1 节，第 6 节的记号）以及每个完备 Hausdorff 拓扑 A-代数 B（第 2 节，习题 28），若元素 $\mathbf{x} = (x_{1}, \ldots, x_{p}) \in B^{p}$ 满足族 $(\alpha_{e,P}\mathbf{x}^{e})$（这里对 $x^{e} = x_{1}^{e_{1}} \ldots x_{p}^{e_{p}}$ 写作 $e = (e_{1}, \ldots, e_{p})$）关于 $N^{p}$ 的有限子集补集滤子在 B 中收敛到 0，则称 x 可代入 P。此族于是可求和，其和记作 $P(\mathbf{x})$。证明使 x 可代入 P 的形式幂级数 $P \in A[[X_{1}, \ldots, X_{p}]]$ 的集合是 $S_{x}$ 的子环 $A[[X_{1}, \ldots, X_{p}]]$，且映射 $P \mapsto P(\mathbf{x})$ 是从 $S_{x}$ 到 B 的同态。

**(c)** 证明若 $\mathbf{x}$ 可代入 $\mathbf{P}$，且 $\mathbf{y} = (y_1, \ldots, y_p)$ 是 $\mathbf{B}^p$ 中的元素，并且对 $y_i$，$1 \leqslant i \leqslant p$ 都是拓扑幂零的，则 $\mathbf{x} + \mathbf{y}$ 可代入 $\mathbf{P}$。

特别地，若 B 中存在一个由拓扑幂零元素组成的 0 的邻域，则对于所有 $P \in A[[X_{1}, \ldots, X_{p}]]$，可代入 P 的 $x \in B^{p}$ 的集合 D 是开的，且从 D 到 B 的映射 $\mathbf{x} \mapsto \mathrm{P}(\mathbf{x})$ 是连续的。

**(d)** 从现在起假设 A 是 Hausdorff 且完备的，并给 $A[[X_{1},\ldots,X_{p}]]$ 赋予拓扑 T。为了使 $P_{1},\ldots,P_{q}$ 中的 q 个形式幂级数 $A[[X_{1},\ldots,X_{p}]]$ 可代入形式幂级数

$$
\mathrm{Q} \in \mathrm{A} [ [ \mathrm{X} _ {1}, \dots , \mathrm{X} _ {q} ] ],
$$

其充要条件是系统 $(\mathbf{P}_{1}(0),\ldots,\mathbf{P}_{q}(0))$ 可代入 Q。

**(e)** 假设 $\mathbf{x}$ 可代入每个 $\mathrm{P}_k$（$1 \leqslant k \leqslant q$），且系统 $(\mathrm{P}_1, \ldots, \mathrm{P}_q)$ 可代入 $\mathbb{Q}$。证明 $\mathbf{x}$ 可代入 $\mathbb{Q}(\mathrm{P}_1, \ldots, \mathrm{P}_q)$，系统 $(\mathrm{P}_1(\mathbf{x}), \ldots, \mathrm{P}_q(\mathbf{x}))$ 可代入 $\mathbb{Q}$，并且当进一步满足下列假设之一时，$\mathbb{Q}(\mathrm{P}_1(\mathbf{x}), \ldots, \mathrm{P}_q(\mathbf{x})) = ((\mathbb{Q}(\mathrm{P}_1, \ldots, \mathrm{P}_q))(\mathbf{x})$：( $\alpha$ ) $\mathbb{B}$ 中存在理想 $n$，使环对 $(\mathbb{B}, n)$ 满足 Hensel 条件，且 $x_i$（$1 \leqslant i \leqslant p$）属于 $n$；( $\beta$ ) 形式幂级数 $\mathbb{Q}$ 是受限的。

**(f)** 取带离散拓扑的 $\mathbf{B} = \mathbf{A} = \mathbf{F}_2$，$\mathbf{P} = \mathbf{X} + \mathbf{X}^2$、$\mathbf{Q} = \sum_{n=0}^{\infty} \mathbf{X}^{2^n}$；则 $\mathbf{P}$ 可代入 $\mathbf{Q}$，$x = 1$ 可代入 $\mathbf{P}$ 和 $\mathbf{Q}(\mathbf{P})$，$\mathbf{P}(x)$ 可代入 $\mathbf{Q}$，但 $\mathbf{Q}(\mathbf{P}(x)) = 0$，而 $(\mathbf{Q}(\mathbf{P}))(x) = 1$。

## 解答

**(a)** 固定一个单项式，乘积的该系数只由有限个输入系数决定，故乘法连续。一个有限坐标限制可先扩至这些单项式的所有因子的有限集合，再统一选一个 $A$ 的开理想。在这组单项式上系数落入开理想的级数构成一个理想，因为每个卷积项都用其中某个因子的系数。这样的理想给出积拓扑的基。偏导的每个系数由一个输入系数乘一个整数得到，也连续。

**(b)** 模 $B$ 的任一开理想 $J$，可代入等价于加权系数族 $(\alpha_{e,P}x^e)$ 只有有限个非零项。和与积的加权系数分别按加法及卷积得到，而模 $J$ 的有限支撑族对两种运算封闭。因此 $S_x$ 为子环，且模 $J$ 的各值由有限和求得并保持环运算。取逆极限给出所求代入同态。

**(c)** 原文的扰动断言一般不成立。令
$$
R=\mathbb Q[t,c_1,c_2,\ldots]/(c_n t^n:n\ge1),\qquad B=A=R[[s]]
$$
带 $s$-进拓扑，取 $P(X)=\sum_{n\ge1}c_nX^n$ 与 $x=t$。在 $x$ 处每项为零。对任一 $m\ge1$，$s^m$ 拓扑幂零，但 $c_n(t+s^m)^n$ 的 $s^m$ 系数为 $n c_n t^{n-1}\ne0$，因为该单项式不在定义 $R$ 的单项式理想内。因此在 $x+s^m$ 处的项族模 $(s^{m+1})$ 有无穷个非零项，不能代入。$sB$ 是由拓扑幂零元组成的零邻域，且 $s^m\to0$，所以例子也否定 $D$ 必为开集。代入映射在实际定义域 $D$ 上仍连续：若两点各坐标模开理想 $J$ 相同，则每个加权项模 $J$ 相同，因两点都可代入，所得和也模 $J$ 相同。

**(d)** 必要性由连续地取常数项得到；充分性一般失败。以上述 $R$ 为离散的完备系数环，用 $P_1(X)=t+X$ 和 $Q(T)=\sum_{n\ge1}c_n T^n$，则 $t=P_1(0)$ 可代入 $Q$，但各 $c_n(t+X)^n$ 的 $X$ 次系数为非零的 $n c_n t^{n-1}$，所以 $P_1$ 不能代入 $Q$。若各 $P_i(0)=0$，则任一有限次数的系数只涉及有限个外层多重指标，所以此常用情形可代入。

**(e)** 若两项可代入的要求未附加 $(\alpha)$ 或 $(\beta)$，则它们也可失败。例如离散的 $A=B=\mathbb F_2$ 上取 $P_1(X)=X$、$Q(T)=\sum_{n\ge0}T^n$、$x=1$。$x$ 可代入 $P_1$，$P_1$ 可在形式上代入 $Q$，但 $Q(P_1)=Q$ 和 $Q(P_1(x))$ 在 $1$ 处均有无穷个非零项。

在 $(\alpha)$ 下，模 $B$ 的任一开理想，$x_i$ 均幂零，所以次数充分大的所有 $x^e$ 均为零。这使所有形式级数在 $x$ 可代入，且从系数积拓扑到 $B$ 的该代入连续，因为模任一开理想每次只需检查有限个系数。对形式合成的有限部分和应用这个连续代入，再取极限，既得 $Q$ 在 $P_k(x)$ 上可代入，也得等式。在 $(\beta)$ 下，模每个开理想只有有限个 $Q$ 系数非零，因此两种合成的相应计算都变成有限次乘加。各 $P_k$ 可在 $x$ 代入，(b) 允许对此有限多项式计算取值，于是模每个开理想两边可代入且相等。由分离性得到所需等式。

**(f)** 在特征 $2$，$(X+X^2)^{2^n}=X^{2^n}+X^{2^{n+1}}$，故形式相加逐项消去后 $Q(P)=X$。在 $x=1$ 有 $P(1)=0$ 因而 $Q(P(1))=0$，但 $(Q(P))(1)=1$。所有题列代入都存在：有限多项式可直接代入，$Q$ 在零点也可代入，形式合成逐系数仅有有限贡献。

---
