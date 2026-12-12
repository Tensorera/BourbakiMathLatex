## 题面

**第 13 题**

令 $\mathbf{R}^n$ 带有通常的内积 $((\xi_i), (\eta_i)) \mapsto \sum_{i=1} \xi_i \eta_i$. 令 $\mathbf{I}(n)$ 为 $\mathbf{R}^n$ 的等距仿射变换群. 它典范地同构于 $\mathbf{GL}(n + 1, \mathbf{R})$ 的李子群, 该子群由矩阵

$$
S = \left( \begin{array}{c c} U & x \\ 0 & 1 \end{array} \right)
$$

其中 $U \in \mathbf{O}(n)$, x 是 $x$$\mathbf{R}^n$ 的任意元素 (类型为 $(n,1)$ 的矩阵). $\mathbf{I}(n)$ 可识别为由 $\mathbf{O}(n)$ 到  的典范嵌入所定义的  与 $\mathbf{R}^n$ 的半直积 (此时矩阵 S 记作 $\mathbf{O}(n)$$\mathbf{GL}(n,\mathbf{R})$$S$$(U,x)$). 令 $p\colon \mathbf{I}(n)\to \mathbf{O}(n)$ 为典范满射, 核为 $\mathbf{R}^n$.

**(a)** 设 $\Gamma$ 是 $\mathrm{I}(n)$ 的离散子群. 考虑 $\tilde{p}(\Gamma)$$p(\Gamma)$ 在 $\mathbf{O}(n)$ 中的闭包 $V$. 证明其单位元连通分支是交换的. (令 V 为 $I$$\mathbf{O}(n)$ 中 I 的一个邻域, 具有练习 11 (d) 的性质, 并且还满足对所有 $d$ 有 $\|U - I\| \leqslant \frac{1}{4}$ ($U \in V$$\operatorname{End}(\mathbf{R}^n)$ 上的范数由 $\mathbf{R}^n$ 上的欧氏范数导出). 反证, 假设存在 $S_1 = (U_1, x_1)$, $S_2 = (U_2, x_2)$, 其中 $U_1$ 和 $U_2$ 属于 V 且不交换. 证明 $V$$(S_1, S_2) = ((U_1, U_2), y)$, 其中

$$
\| y \| \leqslant \frac {1}{4} (\| x _ {1} \| + \| x _ {2} \|).
$$

$S_{k}$. 然后对  归纳定义 $S_{k}=(S_{1},S_{k-1})$. 利用 V 的选取, 证明此序列有无穷多个不同的项, 且在 $k\geqslant3$ 中有界, 矛盾.)$\mathbf{I}(n)$

**(b)** 若 $\Gamma$ 是晶体学群, 即 $\mathrm{I}(n)/\Gamma$ 是紧的, 则证明对所有 $x \in \mathbf{R}^n$, 由  生成的  的仿射子空间 $\mathbf{L}$ 等于 $\mathbf{R}^n$$\Gamma x$$\mathbf{R}^n$. (否则, 对所有 $y \in \mathbf{R}^n$, $\Gamma y$ 的所有点到 $\mathbf{L}$ 的距离都相同; 由于这个距离可以任意大, $\mathrm{I}(n)/\Gamma$ 不是紧的.)

**(c)** 若 $\Gamma$ 是交换的晶体学群, 则 $\Gamma \subset \mathbf{R}^n$. (若 $S = (U, x) \in \Gamma$, 使得 $\mathrm{V} \subset \mathbf{R}^n$ 中由 U 的不动点组成的向量子空间 $U$ 不等于 $\mathbf{R}^n$, 且 $\mathrm{V}^\perp$ 表示 $\mathrm{V}$ 的正交子空间, 则对所有 $S' = (U', x') \in \Gamma$, U' 都保持 $U'$$\mathrm{V}$ 和 $\mathrm{V}^\perp$ 不变. 另一方面, 由于 $U|\mathrm{V}^\perp$ 没有非零不动点, 证明改变原点后可设 $x \in \mathrm{V}$. 根据 (b), 存在 $S' = (U', x') \in \Gamma$, 使 x' 在 $y'$$x'$$\mathrm{V}^\perp$ 上的正交投影 $\neq 0$. 用公式 $Sx'$$S = S'SS'^{-1}$ 计算 Sx', 推出 $U.y' = y'$, 这与 $\mathrm{V}$ 的定义矛盾.

**(d)** 若 $\Gamma$ 是晶体学群, 则 $\Gamma \cap \mathbf{R}^n$ 是秩为 n 的自由交换群, 且 $n$$\Gamma / (\Gamma \cap \mathbf{R}^m)$ 是有限群 (Bieberbach 定理). (令 W 为由 $W$ 生成的 $\mathbf{R}^n$ 的向量子空间. 紧群 $\Gamma \cap \mathbf{R}^n$$p(\Gamma)$ 只有有限个连通分支. 若 $W = \{0\}$, 则由 (a), $\Gamma$ 含有有限指数的交换正规子群 $(a)$$\Gamma_1$; 此时 $\Gamma_1$ 也是晶体学群, 这与 (c) 矛盾. 因而 $(c)$$W \neq \{0\}$. 证明 $p(\Gamma)$ 保持 W 不变且 $W$$p(\Gamma)|W$ 是有限的; 否则存在  中的序列 $(S_m)$, 若 $\Gamma$$S_m = (U_m, x_m)$, 则 $U_m$ 彼此不同且趋于 I; 然后构造 $I$$(I, a_j)S_m(I, a_j)^{-1s_m^1}$, 其中 $(a_j)$ 是 $\Gamma \cap \mathbf{R}^n$ 的一个基, 这将与 $\Gamma$ 离散的假设矛盾. 最后, 为了看出 $W = \mathbf{R}^n$, 证明否则 $\Gamma$ 在 $\mathbf{R}^n/W$ 上的作用将是一个不含非零平移的晶体学群的作用.)$\neq 0$

## 解答

矩阵乘法给出 $(U,x)(V,y)=(UV,x+Uy)$，故得到所述半直积和投影，其核恰为平移群。以下用 $(S,T)=S^{-1}T^{-1}ST$。

**(a)** 在 $\mathrm O(n)\subset\mathrm U(n)$ 中取第 11 题 (d) 的足够小闭邻域 $V$，并令其上 $\|U-I\|\le1/4$，仍可取为交换子稳定且满足第 10 题结论的范数球。若 $S=(U,x), T=(V_0,y)$，则 $(S,T)=(TS)^{-1}(ST)$ 的平移部分为
$$
(V_0U)^{-1}\big((I-V_0)x+(U-I)y\big),
$$
故当两线性部分都在上述邻域时，其模至多 $(\|x\|+\|y\|)/4$。若 $S_1,S_2\in\Gamma$ 的两线性部分在其中且不对易，递推 $S_j=(S_1,S_{j-1})$。第 11 题 (d) 保证线性部分始终在邻域内且不与 $U_1$ 对易，第 10 题却使其趋于 $I$，故有无穷多个互异值。上述估计同时使平移部分有界。所以 $\Gamma$ 在 $\mathrm I(n)$ 的一个紧集内有无穷多个元素，违反离散子群的闭离散性（若有聚点，两个靠近元素的差就趋近单位）。

故 $p(\Gamma)$ 在单位附近的元素两两交换，取闭包后，在一个更小的单位开邻域内仍交换。闭包 $\mathcal V$ 的单位连通分支由该邻域与分支的交生成，因为所有单位开邻域生成开且闭的子群。这个生成群交换，故 $\mathcal V^0$ 交换。

**(b)** 若 $L$ 为 $\Gamma x$ 的仿射张成，它受 $\Gamma$ 保持，故距离 $d(y,L)$ 是 $\Gamma$-不变函数。若 $L\ne\mathbb R^n$，该函数连续且无界。将 $S\mapsto d(S(0),L)$ 下沉到 $\Gamma\backslash\mathrm I(n)$，就得到一个连续无界函数，然而该左商与题给紧右商由取逆同胚，矛盾。因此 $L$ 是全空间。

**(c)** 设 $S=(U,x)\in\Gamma$ 且 $U\ne I$，令 $V=\ker(U-I)$。任意 $S'=(U',x')\in\Gamma$ 的线性部分与 $U$ 交换，所以保 $V,V^\perp$。在 $V^\perp$ 上 $I-U$ 可逆，平移原点可消去 $x$ 在该子空间的分量，故可设 $x\in V$。由 $S'S=SS'$ 的平移部分得
$$
(I-U')x=(I-U)x'.
$$
左边在 $V$，右边在 $V^\perp$，故皆为零。于是 $x'\in V$ 对所有 $S'$ 成立。这使原点轨道的仿射张成包含在真子空间 $V$，与 (b) 矛盾。所以 $U=I$ 对所有元素成立，即 $\Gamma$ 只含平移。

**(d)** 令 $\Lambda=\Gamma\cap\mathbb R^n$、$W=\operatorname{span}_{\mathbb R}\Lambda$。离散的加法子群 $\Lambda$ 是 $W$ 内的格，故秩为 $\dim W$。若 $W=0$，投影 $p$ 在 $\Gamma$ 上单射。闭包 $\mathcal V$ 是紧李群，仅有有限个连通分支，由 (a) $\mathcal V^0$ 交换。其原像是 $\Gamma$ 中有限指数的交换子群，也为晶体学群（有限覆盖保持紧性）。于是由 (c) 它只含平移，在 $W=0$ 时只能平凡。这将使 $\Gamma$ 有限。有限仿射群固定任一点的轨道重心，这个重心的轨道只有一点，在正维空间中违反 (b)。所以正维时 $W\ne0$。

每个线性部分保持 $\Lambda$，因为共轭将平移向量 $a$ 送到 $Ua$。因此它保持 $W$ 及其正交补。在 $W$ 上的线性部分是有限群：一组格基的每个向量都只能被送到同范数的有限多个格点。设 $W\ne\mathbb R^n$，将 $\Gamma$ 投影到 $W^\perp$ 上的等距群，记像为 $\Gamma'$. 该子群离散：若有互异像趋于单位，选提升并左乘 $\Lambda$ 中适当平移，使其 $W$ 向量部分都在同一紧基本平行多面体内。$W^\perp$ 的平移部分有界，线性部分总在紧正交群，所以提升在紧集中有无穷多个互异元素，矛盾。$\Gamma'$ 也不含非零平移：若一个提升只在 $W$ 上可能有非平凡线性部分，取其在 $W$ 上的有限阶次幂，得到 $\Lambda$ 中的平移，其 $W^\perp$ 分量必须为零，故原投影的平移分量已为零。

最后 $\Gamma'$ 在 $W^\perp$ 上余紧：$\Gamma\backslash\mathbb R^n$ 是紧空间 $\Gamma\backslash\mathrm I(n)$ 经取原点像所得的连续像，再投影就是 $\Gamma'\backslash W^\perp$。等价地，$W^\perp$ 被某个紧集的 $\Gamma'$ 平移覆盖（用相对紧的邻域覆盖商并取有限子覆盖），再乘紧的正交群可见 $\Gamma'\backslash\mathrm I(W^\perp)$ 紧。因此 $\Gamma'$ 是正维晶体学群且无非零平移，与已证明的 $W=0$ 情形矛盾。故 $W=\mathbb R^n$，$\Lambda$ 的秩为 $n$，而 $p(\Gamma)$ 在整个 $W$ 上已经有限，正同构于 $\Gamma/\Lambda$，即所求。

---
