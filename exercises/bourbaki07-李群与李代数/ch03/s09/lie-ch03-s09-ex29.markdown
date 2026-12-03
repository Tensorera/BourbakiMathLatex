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

---
