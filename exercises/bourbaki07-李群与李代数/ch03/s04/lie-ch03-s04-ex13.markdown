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

---
