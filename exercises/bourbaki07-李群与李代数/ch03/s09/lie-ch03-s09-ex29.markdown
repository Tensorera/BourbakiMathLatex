## 题面

**第 29 题**

实李群 G 称为 (N) 型，如果它是有限维的，

幂零、连通且单连通。若 G 是这样的群且 g 是其李代数，则当赋予 g 以由豪斯多夫法则定义的群结构时，映射 exp: g → G 是同构（参见第 II 章 §6 第 5 号注记 3）。记 log: G → g 为逆同构。

**(a)** 设 V 是 g 的一个向量 Q-子空间。证明下列条件等价：

**(b)** V 是 $\mathbf{Q}$ 上的 $\mathfrak{g}$ 的李子代数；

**(ii)** $\exp(V)$ 是 G 的子群。

（使用第 II 章 § 6 的练习 5。）

G 的子群 H 要具有 $\exp(V)$ 的形式（其中 V 是 g 的向量 Q-子空间），充要条件是 H 在 G 中饱和（第 II 章 §4，练习 14），即关系 $x \in G$、$x^{n} \in H$、$n \neq 0$ 蕴含 $x \in H$（同上）。若此条件满足，证明 H 是 G 的积分子群，当且仅当 $\log(H)$ 是 g 的李 R-子代数。

**(b)** 设 V 是 g 的一个有限维李 Q-子代数，$(e_{1},\ldots,e_{m})$ 是 V 在 Q 上的一个基，$\Lambda$ 是由 $e_{1},\ldots,e_{m}$ 生成的 V 的子群。利用豪斯多夫法则是多项式这一事实，证明存在一个整数 $d\geqslant1$，使得对于 d 的每个非零倍数整数 r，$\exp(r\Lambda)$ 都是 G 的子群。设 d 为这样的整数，r 为 d 的倍数。证明 $\exp(r\Lambda)$ 离散，当且仅当 $(e_{1},\ldots,e_{m})$ 是 R 上的自由族，即 V $\otimes_{q}R$ 到 g 的典范映射是单射。假设此条件成立；证明 G/exp(r $\Lambda$ ) 紧，当且仅当 V $\otimes_{q}R\to g$ 是双射，即 V 是 g 的一个 Q-型。（为证明充分性，对 g 的幂零类归纳。）

**(c)** 反之，设 $\Gamma$ 是 G 的离散子群，令 $\Gamma$ 为其在 G 中的饱和（第 II 章，同上），并令 $\mathfrak{g}_{\Gamma} = \log (\Gamma) = \mathbf{Q}. \log (\Gamma)$ 为相应的李 $\mathbf{Q}$-子代数。假设 $\mathbf{R}, \mathfrak{g} = \mathfrak{g}$，即 $\Gamma$ 不包含于 G 的任何不同的积分子群中。设 $z$ 是满足 $\neq 1$ 的 $\Gamma$ 的中心元素，令 $x = \log (z)$。证明 $x$ 属于 $\mathfrak{g}$ 的中心。若 $\mathrm{X} = \exp (\mathbf{R}x)$，证明 $\mathrm{X} / (\Gamma \cap \mathrm{X})$ 是紧的，且 $\Gamma$ 在 $\mathrm{G} / \mathrm{X}$ 中的像是离散的。通过对 dim G 归纳，推出 $\mathrm{G} / \Gamma$ 紧，且 $\mathfrak{g}_{\Gamma}$ 是 $\mathfrak{g}$ 的 G-型。若 $\Lambda$ 是 $\mathfrak{g}_{\Gamma}$ 的格，证明存在整数 $d \neq 0$，使得 $\Gamma$ 包含 $\exp (d\Lambda)$，并且 $\exp (d\Lambda)$ 在 $\Gamma$ 中的指数有限。

设 H 是李代数为 $\mathfrak{h}$ 的 G 的积分子群。证明 $\mathrm{H} / (\mathrm{H} \cap \Gamma)$ 紧，当且仅当 $\mathfrak{h}$ 关于 $\mathbf{Q}$-结构 $g_{\Gamma}$ 是有理的（特别地，当 $\mathfrak{h}$ 是 $g$ 的下中心列或上中心列中的一项时成立）。

**(d)** 设 $\Gamma$ 是 $G$ 的离散子群，令 $H$ 是 $G$ 的最小积分子群，包含 $\Gamma$，且 $\mathfrak{h}$ 是其李代数。证明 $H / \Gamma$ 紧，且 $\mathfrak{g} \otimes_{\mathbf{q}} \mathbf{R} \to \mathfrak{g}$ 是单射，其像为 $\mathfrak{h}$。（将 (c) 应用于幂零群 $H$。）

**(e)** 设 $\Gamma$ 是 $G$ 的离散子群。证明存在基 $(x_{1},\ldots ,x_{q})$ 作为 $L(G)$ 的基，具有下列性质：

**(f)** 对所有 $i \in [1, q]$，$\mathbf{R}x_i + \cdots + \mathbf{R}x_q$ 是记为 $\mathfrak{n}_i$ 的 $\mathbf{R}x_{i-1} + \cdots + \mathbf{R}x_q$ 的理想；

**(ii)** 存在 $p \in (1, q]$，使得 $\Gamma$ 恰为如下乘积的集合

$$
\exp (m _ {p} x _ {p}) \exp (m _ {p + 1} x _ {p + 1}) \dots \exp (m _ {q} x _ {q})
$$

其中 $m_{p}, \ldots, m_{q}$ 属于 Z；

**(iii)** 若 $G / \Gamma$ 紧，则 $\{n_1, n_2, \ldots, n_q\}$ 包含 $g$ 的下中心列。（利用 (d) 和命题 16，将其化归为 $G / \Gamma$ 紧的情形。然后利用 (c) 对 $\dim G$ 归纳。）

## 解答

为区分题面以同一符号记下的两个群，以下把 $\Gamma$ 的饱和记为 $\Gamma^{\mathrm{sat}}$，并记 $\mathfrak g_\Gamma=\log(\Gamma^{\mathrm{sat}})$。

**(a)** 第 II 章 §6 练习 5 给出有理 Hausdorff 群与幂零 $\mathbb Q$-Lie 代数的对应：群乘法与有理幂所生的子结构，对应于有理线性组合与括号所生的 Lie 子代数。这里 $(\exp x)^{1/m}=\exp(x/m)$。故对有理向量子空间 $V$，$\exp V$ 为子群当且仅当 $V$ 对括号封闭；对子群 $H$，其饱和性恰等价于它对有理幂封闭，亦即 $\log H$ 是 $\mathbb Q$-Lie 子代数。若 $\log H$ 更是实 Lie 子代数，指数把它映到相应积分子群。反之，实 Lie 子代数的指数像本身是子群，又由该子代数的指数邻域生成，故恰是相应积分子群。

**(b)** 把 BCH 多项式在给定基中展开，其一次部分为 $x+y$，所有较高次项都有有理系数。取 $d$ 为其系数分母的公倍数。若 $d\mid r$，代入 $x,y\in r\Lambda$，每个次数 $k\ge2$ 的项的坐标是 $r^k$ 乘分母整除 $d$ 的有理数，故在 $r\mathbb Z$ 中；求逆仅为取负。因此 $\exp(r\Lambda)$ 是子群。指数是微分同胚；实线性独立时，$r\Lambda$ 是其张成空间中的通常格。反之，离散的实向量加法子群的秩等于其张成空间的维数，而 $r\Lambda$ 的秩为 $m$，故离散性强制实线性独立。

令 $H=\exp(\mathbb RV)$。若 $H\ne G$，幂零 Lie 代数中任一真子代数可沿单步正规化扩张为全代数：若 $\mathfrak b\ne\mathfrak g$，取下中心列最后一个不包含于 $\mathfrak b$ 的项，从中取 $x\notin\mathfrak b$，则 $[\mathfrak g,x]\subseteq\mathfrak b$。顺次选取补方向，通过每步对余维一的正规子群取商，得到 $G/H$ 是正维欧氏空间。因此 $G/\exp(r\Lambda)$ 不紧，因为它连续满射到 $G/H$。若 $H=G$，下述 (c) 的中心归纳正好证明紧性，其证明不使用 (b) 的此方向。

**(c)** 设 $\mathbb R\mathfrak g_\Gamma=\mathfrak g$。若 $\dim G>0$，则 $\Gamma$ 非平凡。幂零群 $\Gamma$ 有非单位中心元 $z=\exp x$。由 $z$ 与 $\Gamma$ 交换，伴随算子 $e^{\operatorname{ad}x}$ 固定 $\log\Gamma$。因 $\operatorname{ad}x$ 幂零，$e^{\operatorname{ad}x}-1$ 与 $\operatorname{ad}x$ 具有相同的核，故 $[x,\log\Gamma]=0$。这些向量实张成 $\mathfrak g$，所以 $x$ 中央。$X=\exp(\mathbb R x)$ 是闭中央直线，$\Gamma\cap X$ 是非零离散格。为证明商像 $\bar\Gamma$ 离散，若其元素趋于单位，可用局部截面选择代表，使各代表 $\gamma_j\in\Gamma$ 等于趋于单位的截面值乘某个 $X$ 元素。各 $\gamma_j$ 可乘 $\Gamma\cap X$ 中的元素，把这个 $X$ 因子调到固定紧区间。因此有收敛子列；由于 $\Gamma$ 闭且离散，该子列最终常值。于是单位在 $\bar\Gamma$ 中孤立，$\bar\Gamma$ 离散。

$G/X$ 仍是 (N) 型且 $\log\bar\Gamma$ 实张成其代数。归纳给出商群模 $\bar\Gamma$ 紧，且相应有理代数是商 Lie 代数的 $\mathbb Q$-型。基空间 $(G/X)/\bar\Gamma$ 上有局部截面，$G/\Gamma$ 在其上的纤维同构于紧的 $X/(\Gamma\cap X)$，且局部由相同截面平凡化，因此 $G/\Gamma$ 紧。饱和群映到商中的饱和群上：若 $\bar u^m\in\bar\Gamma$，任取提升 $u$，则 $u^m=\gamma v$，其中 $v\in X$，把 $u$ 乘 $v^{-1/m}$ 即得到饱和群中的提升。又 $\Gamma^{\mathrm{sat}}\cap X$ 的对数是 $\mathbb Qx$，因为它是循环格 $\Gamma\cap X$ 在 $X$ 中的饱和。故 $\mathfrak g_\Gamma$ 比商的有理型多一维，且实张成 $\mathfrak g$，所以它是 $\mathbb Q$-型。

若 $\Lambda$ 是该有理型的满格，取它的格基 $e_i$。每个 $\exp e_i$ 都有一个正整数幂属于 $\Gamma$。为保证整格而不只是基向量落到 $\log\Gamma$，先在有理型中选一条由中央商逐级提升得到的完整有理旗标及适配基 $u_1,\ldots,u_n$。第二类坐标映射
$$
(t_1,\ldots,t_n)\longmapsto\log\left(\exp(t_1u_1)\cdots\exp(t_nu_n)\right)
$$
及其逆均为有理系数多项式：从中央最末一维取商归纳求前面的坐标，末坐标由中央直线上的一次差求出。取整数 $M$ 使所有 $\exp(Mu_i)\in\Gamma$。将逆坐标写在 $e_i$ 基下，因其常数项为零，取足够可除的 $d$，可使 $d\Lambda$ 的逆坐标都属于 $M\mathbb Z$，从而 $\exp(d\Lambda)\subseteq\Gamma$。再令 $d$ 为 (b) 所要求整数的倍数，使此集合是子群；它在 $G$ 中余紧。于是 $\Gamma/\exp(d\Lambda)$ 作为紧商中的闭离散纤维是有限的。

若 $\mathfrak h$ 关于此有理型有理，取 $\mathfrak g_\Gamma$ 中实张成 $\mathfrak h$ 的基，逐个乘整数使其指数属于 $\Gamma\cap H$，再在 $H$ 上用 (c)，得所求紧性。反之，若 $H/(\Gamma\cap H)$ 紧，而 $\log(\Gamma\cap H)$ 张成真子代数，则像 (b) 一样有到正维欧氏空间的连续满射，矛盾。因此这些属于 $\mathfrak g_\Gamma$ 的对数生成 $\mathfrak h$，即有理。上、下中心列由有理结构常数求解齐次线性方程或取括号张成，所以都由有理子代数诱导。

**(d)** 最小的积分子群就是 $H=\exp(\mathbb R\log\Gamma)$，因为 $\mathbb R\log\Gamma$ 是由 $\mathfrak g_\Gamma=\mathbb Q\log\Gamma$ 实扩张得到的 Lie 子代数。$H$ 自身是 (N) 型。对它应用 (c)，得 $H/\Gamma$ 紧及 $\mathfrak g_\Gamma\otimes_\mathbb Q\mathbb R\simeq\mathfrak h$，从而题面中的映射应从 $\mathfrak g_\Gamma\otimes_\mathbb Q\mathbb R$ 出发。

**(e)** 先设 $G/\Gamma$ 紧。取 $\mathfrak g$ 的最后一个非零下中心列项，它是中央有理子空间，由 (c) 可取其中一条中央直线 $X$，使 $\Gamma\cap X$ 由 $\exp x_q$ 生成。对 $G/X$ 与 $\Gamma$ 的像归纳，按给出的基提升 $\bar x_1,\ldots,\bar x_{q-1}$，同时选 $\exp x_i\in\Gamma$（先提升指数再取对数）。尾空间的理想关系由商提升，最后一维本身中央。每个 $\gamma\in\Gamma$ 在商中有归纳给出的整数乘积表示，除去相同乘积，余因子在 $\Gamma\cap X$，因此得到 (ii)。每个非零下中心列项含所选末项中的这条直线，故从商中的下中心列拉回即得 (iii)，唯一可能映成零的非零项就是此中央直线本身。零项按惯例加入 $\mathfrak n_{q+1}=0$。

一般情形在 (d) 的 $H$ 上使用已证的紧商情形，将所得旗标延伸到 $\mathfrak g$，每步用 (b) 的正规化扩张加入一维，并将新向量排于前面。这样 $\Gamma$ 恰由基的后 $\dim H$ 项作整数乘积。若 $\Gamma=\{1\}$ 且 $q>0$，应允许 $p=q+1$，用空乘积表示；题面把 $p$ 限制在 $1,\ldots,q$，遗漏了这个平凡情形。

---
