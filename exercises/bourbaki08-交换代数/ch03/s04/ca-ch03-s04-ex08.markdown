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

---
