## 题面

在第 II 章的所有习题中，我们按照 II，第 236 页推论 3，把 $R^{n}$（相应地，$(\mathbf{R}/\mathbf{Z})^{n}$、$Z^{n}$）的对偶与 $R^{n}$（相应地，$Z^{n}$、$(\mathbf{R}/\mathbf{Z})^{n}$）等同。对 $R^{n}$ 中的 x 与 y，我们记 $x \cdot y = \sum_{i} x_{i} y_{i}$。我们置 T = R/Z，并给 T 赋以其实 Lie 群结构（LIE，III，第 105 页，命题 11）。我们常把函数 f 的 Fourier 变换记作 $\widehat{f}$。

对每个非零实数 t，我们记 $s(t) = t/|t|$，并置 $s(0) = 0$（符号函数）。

若 E 是一个拓扑向量空间，$(x_{h})_{h\in\mathbf{Z}}$ 是 E 的元素的一个族，我们称通项为 $x_{h}$ 的级数在 E 中对称收敛到 $x\in E$，如果序列 $(s_{n})_{n\geqslant1}$（由

$$
s _ {n} = \sum_ {- n \leqslant h \leqslant n} x _ {h}
$$

所定义）在 E 中收敛到 $x$。

局部紧拓扑空间 X 上的概率测度是总质量为 1 的正测度。我们用 $\mathcal{P}(\mathrm{X})$ 表示 X 上概率测度所成的集合。

除另有说明外，G 表示一个局部紧交换拓扑群。

设 $k \in Z$。映射 $x \mapsto x^{k}$（从 G 到 G 的映射）是单射，当且仅当 $\chi \mapsto \chi^{k}$（$\widehat{G}$ 到 $\widehat{G}$ 的映射）是满射。

## 解答

对任何 $k$，对偶的零化子关系给出 $x\mapsto x^k$ 是单射，当且仅当 $\chi\mapsto\chi^k$ 的像稠密。满射总蕴含稠密，而逆命题一般不成立。若原同态是到其像的拓扑嵌入（例如 $G$ 紧或离散），特征标可先定义在该像上，再从其闭包延拓，故这时有满射。

反例取 $k=p$ 为素数，令 $G$ 是可数个 $\mathbf Q_p$ 关于 $\mathbf Z_p$ 的限制积，用加法记号。$x\mapsto px$ 是单射，而 $pG$ 是由那些最终属于 $p\mathbf Z_p$ 的序列组成的子群，严格小于 $G$，例如常数序列 $(1,1,\ldots)$ 不在其像。由习题 12 以及 $\mathbf Q_p$ 的自对偶（$\mathbf Z_p$ 的零化子正是自身），$\widehat G$ 也同构于 $G$，其 $p$ 次幂映射正是坐标乘 $p$，所以不满射。

---
