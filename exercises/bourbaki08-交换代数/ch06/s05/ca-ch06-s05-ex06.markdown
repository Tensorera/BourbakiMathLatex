## 题面

**第 6 题** ¶

(a) 设 A 为赋值环，M 为 A-模，M' 为 M 的子模。证明 M' 为 M 的纯子模（第一章 § 2，习题 24）的充要条件是：对所有 $\alpha \in A$，M' ∩ ($\alpha$ M) = $\alpha$ M'。

**(b)** 设  是 $\mathbf{M}'$ 的纯子模，并且若在 $\mathbf{M}$ 上赋予这样的拓扑：$\mathbf{M}'$（其中 $\alpha\mathbf{M}'$）构成 0 的基本邻域系，则 $\alpha \in \mathbf{A}, \alpha \neq 0$ 线性紧。证明对每个元素 $0$$\mathbf{M}'$，存在 $x \in \mathbf{M}$，使得 $y' \in \mathbf{M}'$ 具有如下性质：对所有满足 $x' = x + y'$ 的 ，都有 $\alpha \in \mathbf{A}$。（对于每个满足  的 $x + \mathbf{M}' \in \alpha(\mathbf{M} / \mathbf{M}')$，考虑 $x' \in \alpha\mathbf{M}$$\alpha \in \mathbf{A}$ 的子集 ，它由满足 $x + \mathbf{M}' \in \alpha(\mathbf{M} / \mathbf{M}')$$\mathrm{S}_{\alpha}$ 的  组成。）$\mathbf{M}'$$y_{\alpha}'$$x + y_{\alpha}' \in \alpha\mathbf{M}$ 组成。）

**(c)** 设 A 为线性紧赋值环；令 K 为 A 的分式域。证明：若 M 是无挠 A-模，且 $\mathbf{M}_{(\mathbf{K})}$ 有可数基，则 M 是一族可数个秩 1 的 A-模的直和。（将 M 看作递增的纯子模序列 $(\mathbf{M}_{i}^{\prime})$ 的并，其中 $M_{i}^{\prime}$ 的秩为 i，并对每个 i 将 (b) 应用于 $M_{i}^{\prime}$ 及其子模 $M_{i-1}^{\prime}$。）

**(d)** 在 (c) 中关于 A 与 M 的假设下，令 N 为 M 的有限秩纯子模。证明 N 是 M 的直因子（注意，每个作为有限个秩 1 的 A-模之直和的 A-模都是线性紧的，并使用 (b)）。

**(e)** 在 (b) 中关于 M 与  的相同假设下，证明对所有 $M'$，存在 $x \in M$，使得 $y' \in M'$ 的湮没子等于元素 $x' = x + y'$ 的湮没子。（令 a 为 $x + M' \in M/M'$ 的湮没子；对所有 $x + M'$，令 $\alpha \in a$ 为 M' 的子集，它由满足 $T_{\alpha}$ 的  组成；证明 $M'$$y'$ 的交非空。）$\alpha(x + y') = 0$$T_{\alpha}$ 的交非空。）

**(f)** 设 A 为赋值环，并满足对每个理想 ，A-模 A/a（带离散拓扑）线性紧。证明每个有限生成的无挠 A-模 M 都是有限个单生成 A-模的直和。（若 $a \neq 0$ 是 M 的一组生成元，则对 n 作归纳，取一个湮没子最小的 $(z_{i})_{1 \leqslant i \leqslant n}$，并注意它生成的 M 的子模是纯的。）$z_{i}$，并注意它生成的 M 的子模是纯的。）

## 解答

**(a)** 纯性等价于每个右端属于 $M'$ 的有限线性方程组只要在 $M$ 中可解，便在 $M'$ 中可解。有限矩阵在赋值环上可用初等行列变换化为对角矩阵：非零系数中必有一个整除其他系数，移到枢轴位置并消去所在行列，再重复。故只需检验单个方程 $\alpha y=x$。这一条件正是 $M'\cap\alpha M=\alpha M'$。

**(b)** 对可用的 $\alpha\ne0$，集合 $S_\alpha=\{y\in M':x+y\in\alpha M\}$ 是非空的 $\alpha M'$ 陪集，由 (a) 可知方向子模确为 $\alpha M'$。这些方向子模开闭；有限族中主理想最小的一项给出的陪集包含在其他项中。线性紧性给出 $\bigcap S_\alpha$ 的一个元素。若 $\alpha=0$ 也可用，则 $x\in M'$，直接取 $y=-x$。

**(c)** 先证明秩一商时的分裂。设 $M'$ 和 $M$ 无挠，$M/M'$ 无挠秩一，且 $M'$ 的离散拓扑线性紧。离散拓扑同样可用于 (b) 的证明。给商的一个非零元 $\bar x$ 选择具有 (b) 性质的代表 $x'$，将商嵌入 $K$ 并归一化 $\bar x\mapsto 1$。若 $q\in M/M'\subset K$，则 $qx'\in K\otimes M$ 实际属于 $M$：$q\in A$ 时直接成立，否则 $q=1/\alpha$，而 $1\in\alpha(M/M')$ 蕴含 $x'\in\alpha M$。故 $q\mapsto qx'$ 给出截面。

赋值环若关于其赋值拓扑线性紧，其所有理想在该拓扑下闭，故离散拓扑也线性紧。由第 5 题中嵌套陪集的证明，$K$ 的任一秩一子模的所有陪集也有同样的交性质。具体地，只要方向子模有一项为 $K$ 的真子模，它就包含于某个主分式理想，平移、缩放后可用 $A$ 的线性紧性；若方向子模都为 $K$，结论显然。因此有限个秩一模的直和对离散拓扑线性紧。

取 $K\otimes_A M$ 的可数基 $\{e_i\}$，令 $M_i=M\cap\sum_{j\le i}Ke_j$。每个商 $M_i/M_{i-1}$ 无挠秩一，各 $M_{i-1}$ 为纯子模。归纳用前两段得 $M_i=M_{i-1}\oplus L_i$，其中 $L_i$ 秩一。取并即 $M=\bigoplus_i L_i$。基有限时同一个论证在有限步终止。

**(d)** $M/N$ 无挠，由 (c) 分解为秩一模。$N$ 由 (c) 是有限个秩一模之和，离散时线性紧。对每个秩一分量的逆像使用 (c) 的第一个论证，各自选取截面。将这些截面取直和即得 $M/N\to M$ 的截面。

**(e)** 记 $\mathfrak a=\operatorname{ann}(\bar x)$。若 $\alpha\in\mathfrak a$，则 $\alpha x\in M'\cap\alpha M=\alpha M'$，故 $T_\alpha$ 是非空的 $\ker(\alpha:M'\to M')$ 陪集。核因线性紧拓扑为 Hausdorff 而闭。有限多个 $\alpha$ 中，一个主理想包含其余各项，由此项给出的 $T_\alpha$ 包含在其他项中。因此存在共同的 $y$，使 $\mathfrak a(x+y)=0$。反向包含由商映射立即得出。

**(f)** 先证明有限生成非零模 $M$ 存在纯循环子模。取 $M/\mathfrak mM$ 的一组基并提升为生成元 $z_1,\ldots,z_n$，记 $I=\operatorname{ann}M$。至少有一个 $z_i$ 的零化子为 $I$，因为这些零化理想全序且交为 $I$。如果每个此类 $z_i$ 均可在其模 $\mathfrak mM$ 的陪集中改为零化子严格较大的元，把它们全部换掉，仍是生成元（Nakayama 引理），却使所有零化子严格含 $I$，矛盾。因此可选 $z$，使其零化子在同一个陪集中最大。若 $rz=sw\ne0$ 且 $rz\notin sAz$，则 $s=rp$，其中 $p\in\mathfrak m$；这使 $z-pw$ 在同一陪集中且被 $r$ 零化。矛盾。于是 $Az$ 纯。这一步补充了题目的提示，单独选取零化子最小的任意生成元并不足以证明纯性。[Fuchs 与 Salce，《Uniserial modules over valuation rings》，引理 13、定理 15](https://www.academia.edu/180333598/Uniserial_modules_over_valuation_rings)

令 $S=Az$。由于 $M$ 为挠模，$S\simeq A/I$ 线性紧（离散拓扑）。对由较少元素生成的 $M/S$ 归纳，得到有限个循环直和项。对每个循环生成元用 (e) 选择具有同一个零化子的提升；(e) 的陪集论证在 $S$ 的离散拓扑下成立。各提升定义相应循环项的截面，合在一起即 $M\simeq S\oplus M/S$。

---
