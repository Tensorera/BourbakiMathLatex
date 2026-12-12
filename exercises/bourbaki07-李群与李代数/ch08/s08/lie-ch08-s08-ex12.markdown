## 题面

**第 12 题** ¶

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

a) 令 $\lambda, \mu \in \mathfrak{h}^*$。从 $\mathfrak{g}$ 到 $Z(\mu)$ 的每个非零 $Z(\lambda)$-同态都是单射。（使用第6节的命题6。）

**b)** 令 $r \in \mathbf{N}$，令 A 为 $\mathbf{N}^r$ 的有限子集，且 $m = \mathrm{Card}(\mathrm{A})$。对于 $\xi \in \mathbf{N}^r$，令 $s(\xi)$ 表示 $\xi$ 的坐标之和，并令 $\mathfrak{P}_{\mathrm{A}}(\xi)$ 表示满足 $(n_{\alpha})_{\alpha \in \mathrm{A}}$ 中每个整数 $\geq 0$ 且 $\xi = \sum_{\alpha \in \mathrm{A}} n_{\alpha}\alpha$ 的这类族的数目。则有 $\mathfrak{P}_{\mathrm{A}}(\xi) \leq (s(\xi) + 1)^m$，对所有 $\xi \in \mathbf{N}^r$ 成立。（对 $m$ 作归纳论证。）

**c)** 令 $\lambda, \mu \in \mathfrak{h}^*$。证明 $\dim \operatorname{Hom}_{\mathfrak{g}}(\mathrm{Z}(\mu), \mathrm{Z}(\lambda)) \leq 1$。（令 $\varphi_1$ 和 $\varphi_2$ 为非零 $\mathfrak{g}$-同态，从 $\mathrm{Z}(\mu)$ 到 $\mathrm{Z}(\lambda)$。若 $\operatorname{Im}(\varphi_1) = \operatorname{Im}(\varphi_2)$，则由§6的命题5，$\varphi_1$ 和 $\varphi_2$ 线性相关。设 $\operatorname{Im}(\varphi_1) \neq \operatorname{Im}(\varphi_2)$。若 $\mathrm{Z}(\mu)$ 是单的，则 $\operatorname{Im}(\varphi_1) + \operatorname{Im}(\varphi_2)$ 是直和；推出 $\mathfrak{P}(\xi + \lambda - \mu) \geq 2\mathfrak{P}(\xi)$ 对所有 $\xi \in \mathfrak{h}^*$ 都成立，这与 $b$ 矛盾。在一般情形下，使用相关习题。）

当 $\dim\operatorname{Hom}_{\mathfrak{g}}(\mathrm{Z}(\mu),\mathrm{Z}(\lambda))=1$ 时，滥用记号写作 $\mathrm{Z}(\mu)\subset\mathrm{Z}(\lambda)$。d) 令 $\nu\in\mathfrak{h}^{*}$。使得 $\lambda\in\mathfrak{h}^{*}$ 的 $\mathrm{Z}(\lambda-\nu)\subset\mathrm{Z}(\lambda)$ 的集合在 $\mathfrak{h}^{*}$ 的 Zariski 拓扑中是闭集。

## 解答

**a)** 非零同态把最高权向量送到非零 $uv_\lambda$。在 PBW 所给的两个 $U(\mathfrak n^-)$ 模型中，这就是右乘 $u$；PBW 伴随分次为整环，故它是单射。

**b)** 须取 $A\subset\mathbf N^r\setminus\{0\}$。若含零，一旦有一个解便由零向量的系数给无穷多个解。对每个非零生成元，解中的系数至多 $s(\xi)$，故至多有 $(s(\xi)+1)^m$ 种系数组。

**c)** 若源单而两像不同，交为零。设 $\delta=\lambda-\mu\in Q_+$，比较 $\mu-\xi$ 的权重数得 $P(\xi+\delta)\ge2P(\xi)$。取 $\xi=n\delta$ 迭代，$P(n\delta)\ge2^n$，与 b) 的多项式上界矛盾；若 $\delta=0$，立即矛盾。像相同的两个同态比例相差一个源的自同构，而它在唯一最高权线上为标量。一般情形由习题 11 在源内取一个单 Verma 子模。两个同态在该子模上比例相同，因此一个线性组合消掉该非零子模，按 a) 只能为零。

**d)** 若 $\nu\notin Q_+$，集合为空。否则，在以 PBW 基一致识别的 $Z(\lambda)_{\lambda-\nu}$ 中寻找被全部正单根算子杀掉的非零向量。映射到有限个后一权空间之直和的矩阵元素由括号递推给出，都是 $\lambda$ 的多项式。非零核等价于相应满列秩子式全部为零，故为闭集。

---
