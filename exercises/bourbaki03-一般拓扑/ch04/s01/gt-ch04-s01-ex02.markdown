## 题面

a) 设 G 是一个格序交换群。对 G 中每个 $x \geqslant 0$ ，令 $\mathbf{I}(x)$ 表示 G 中的区间 $[-x, x]$ 。G 的一个非空族 $(c_{\alpha})$ （由元素 $\geqslant 0$ 组成）使得诸区间 $\mathbf{I}(c_{\alpha})$

构成 G 上与 G 的群结构相容的拓扑 $\mathfrak{G}$ 在点 0 处的基本邻域系，当且仅当 $c_{\alpha}$ 组成的集合是有向的（关于关系 $\geqslant$ ），且对每个 $\alpha$ 存在 $\beta$ 使 $2c_{\beta} \leqslant c_{\alpha}$ 。如果这些条件满足，G 到 G 中的映射 $x \to x^{+}$ 一致连续。$\mathfrak{G}$ 是 Hausdorff 的当且仅当 $\inf c_{\alpha} = 0$ ；且在这种情形 $\mathfrak{G}$ 与 G 的序群结构相容。

b) 在群 $G = Z^{N}$ （可数无穷多个全序群 Z 的乘积）上，没有用 a) 的程序定义的非离散拓扑，但诸因子 Z 上的离散拓扑的乘积是 G 上的一个拓扑，它与 G 的序群结构相容，它是 Hausdorff 的且非离散的。

c) 在全序群 G 上，用 a) 的程序定义的唯一 Hausdorff 拓扑是拓扑 $\mathcal{G}_{0}(G)$ （第一章，§ 2，习题 5）。

## 解答

**a)** 若这些区间构成零邻域基，有限交中包含某一基成员，等价于某个 $c_\beta$ 不大于所给各 $c_\alpha$。由加法连续可使 $I(c_\beta)+I(c_\beta)\subset I(c_\alpha)$，特别有 $2c_\beta\le c_\alpha$。反之，这两个条件保证向下滤过、对称及 $I(c_\beta)+I(c_\beta)\subset I(c_\alpha)$。按平移给出一套群拓扑的零邻域基。若 $x-c\le y\le x+c$ 且 $c\ge0$，由保序性及
\[
(x+c)\vee 0\le(x+c)\vee c=(x\vee0)+c
\]
得 $x^+-c\le y^+\le x^++c$，故正部一致连续。

拓扑 Hausdorff 等价于 $\bigcap_\alpha I(c_\alpha)=\{0\}$，这恰等价于 $\inf_\alpha c_\alpha=0$：若交为零，则任一下界 $b$ 的正部仍为下界且必为零；反向对交中的元素取绝对值即可。Hausdorff 时正锥为 $x\mapsto x^+$ 的不动点集，故闭。

**b)** 印本把 $G$ 写成了直积 $\mathbb Z^{\mathbb N}$，这时第一断言不成立。取 $c_n(j)=\lfloor j/2^n\rfloor$（$j\ge1$）。有 $2c_{n+1}\le c_n$，下确界为零，而每个 $c_n$ 都非零。所以由 a) 得到一个非离散 Hausdorff 拓扑。若改为有限支撑直和 $\mathbb Z^{(\mathbb N)}$，第一断言才成立：从一个有限支撑的 $c_\alpha$ 出发连续用减半条件，有限步必得到全零向量，从而离散。另一方面，直积的因子离散乘积拓扑是 Hausdorff、非离散，正锥是各坐标非负条件的闭交，所以与序相容；它在直和上的限制也有这些性质。

**c)** 对全序 $G$，若所得拓扑 Hausdorff 且非离散，则每个 $c_\alpha>0$，而下确界为零使它们在所有正元中向下共尾。因此这些对称区间给出序拓扑（每个本身含一个开区间，也在任意给定零邻域内有一个足够小者）。若 $G$ 有最小正元，则任何 Hausdorff 的这样的族必含零，所以所得拓扑也是序拓扑，即离散拓扑。但在无最小正元时，原文“唯一 Hausdorff”还需排除允许 $c_\alpha=0$ 所得的离散拓扑，后者始终可由 a) 得到。

---
