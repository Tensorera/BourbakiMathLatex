## 题面

**第 23 题** ¶

设 G 是实李群, $c = (\mathrm{U}, \phi, \mathrm{E})$ 是以单位元 e 为中心的 G 的流形上的一个图. 若 $e$$x \in \mathrm{U}$, 令 $|x|_c$ 表示 Banach 空间 E 中 $\phi(x)$ 的范数.

**(a)** 证明若 $c' = (\mathbf{U}', \phi', \mathrm{E}')$ 是以 e 为中心的另一个图, 则存在常数 $e$$\lambda > 0$ 和 $\mu > 0$, 使得

$$
\mu | x | _ {c} \leqslant | x | _ {c ^ {\prime}} \leqslant \lambda | x | _ {c}
$$

对所有充分接近 e 的 $x \in G$ 都成立.

**(b)** 证明对所有 $\rho > 0$, 存在包含于  的 e 的邻域 $\mathbf{U}_{\rho}$, 使得对 $e$ 中的 $\mathbf{U}$$x, y$, $\mathbf{U}_{\rho}$$(x, y) \in \mathbf{U}_{\rho}$, 且

$$
\left| (x, y) \right| _ {c} \leqslant \rho . \inf (\left| x \right| _ {c}, \left| y \right| _ {c}).
$$

**(c)** 假设 $\mathbf{G}$ 是有限维的. 令 $\Gamma$ 为 $\mathbf{G}$ 的离散子群. 对 $0 < \rho < 1$ 使用 (b), 并选取相对紧的 $\mathrm{U}_{\rho}$. 集合 $\mathrm{U}_{\rho} \cap \Gamma$ 是有限的. 令

$$
\{e = \gamma_ {0}, \gamma_ {1}, \dots , \gamma_ {m} \}
$$

是它的元素, 并按如下方式编号:

$$
\left| \gamma_ {0} \right| _ {c} \leqslant \left| \gamma_ {1} \right| _ {c} \leqslant \dots \leqslant \left| \gamma_ {m} \right| _ {c}.
$$

证明若 $i \leqslant m$ 且 $j \leqslant m$, 则换位子 $(\gamma_{i}, \gamma_{j})$ 等于某个  的 $\gamma_{k}$. 推出由 $k < \inf(i,j)$$\mathrm{U}_{\rho} \cap \Gamma$ 生成的子群是类 $\leqslant m$ 的幂零群.

由上述结果推出存在 e 的一个邻域 $\mathbf{V}$, 使得对每个 $e$ 的离散子群 $\Gamma$, 都存在包含  的 $\mathbf{G}$ 的幂零积分子群 $\mathbf{N}$.$\mathbf{G}$$\mathbf{V} \cap \Gamma$

**(d)** 假设 G 是连通且有限维的, 并包含离散子群的递增序列 $D_{n}$, 其并在 G 中稠密. 则 G 是幂零的. (利用 (c), 证明存在一个中心的单参数子群 H, 它与充分大的 n 所对应的 $D_{n}$ 相交于一个不同于 e 的点. 按  归纳, 根据 H 是闭的还是相对紧的区分两种情形 (练习 21 (a)).

## 解答

**(a)** 两图之间的变换及其逆在零点连续可微且把零点送到零，所以在足够小的球上各有有界的 Lipschitz 常数（沿线段积分导数）。对它及逆分别作估计，即得所给双边界。

**(b)** 在图 $c$ 的坐标中，交换子映射的两变量轴上恒为零。和 §5 第 1 题双积分余项一样，在一个足够小的球内可估计
$$
|(x,y)|_c\le M|x|_c|y|_c.
$$
选球半径 $\delta$ 使 $M\delta<\min(1,\rho)$，并保证交换子在图内，则该球的原像 $U_\rho$ 满足给定界，交换子仍在该球中。

**(c)** 有限维时取上述球相对紧。离散子群是闭的，故在紧集中只有有限多个元素。若两个编号皆正，则交换子的范数严格小于两者较小范数（或它为单位），因此其编号 $k<\min(i,j)$。若其中一个为零，交换子直接为单位。令 $\Gamma_i=\langle\gamma_0,\ldots,\gamma_i\rangle$。各 $\gamma_j$ 的共轭将 $\gamma_\ell$（$\ell\le i$）变为它乘一个较低编号的元。由 $i$ 归纳，$\Gamma_i$ 在这些共轭下稳定且共轭映射到自身为满射：在较低的已为自同构，而最高生成元模较低者不变。故 $\Gamma_i\lhd\Gamma_m$，且 $(\Gamma_m,\Gamma_i)\subset\Gamma_{i-1}$。这条长度 $m$ 的中心列证明生成子群幂零。

为得统一的积分子群，预先选取上述邻域 $V$ 足够小，使两元素的乘积和小共轭都在指数图的可计算域，且对 $\gamma\in V$，$\log(\operatorname{Ad}\gamma)=\operatorname{ad}\log\gamma$ 可由收敛的算子对数求得。对 $V\cap\Gamma$ 作上面的排序，写 $v_i=\log\gamma_i$、$W_i=\operatorname{span}(v_0,\ldots,v_i)$。证明对每个 $j$，$\operatorname{Ad}\gamma_j$ 保持所有 $W_i$，在 $W_i/W_{i-1}$ 上恒等，并且 $[v_j,W_i]\subset W_{i-1}$。从 $W_0=0$ 开始，假设前阶已证。由 $\gamma_j^{-1}\gamma_i\gamma_j=\gamma_i(\gamma_i,\gamma_j)$，右侧的第二项有对数在 $W_{i-1}$。因 $W_{i-1}$ 是李子代数且受 $\operatorname{ad}v_i$ 稳定（归纳已知 $[v_j,W_{i-1}]\subset W_{i-2}$ 对所有 $j$），BCH 的对数在 $v_i+W_{i-1}$。从而 $\operatorname{Ad}\gamma_j^{-1}$ 在 $W_i$ 上稳定，模 $W_{i-1}$ 恒等。有限维中其逆也如此，再取算子对数，得到 $[v_j,W_i]\subset W_{i-1}$。这完成归纳。故 $W_m$ 为幂零李子代数，其积分子群 $N$ 是幂零的（由单连通幂零 BCH 群映入），且包含所有 $\gamma_i=\exp v_i$。邻域的选取仅由 $G$ 决定。

**(d)** 采用 (c) 中固定的 $V$。令 $\mathfrak n_n=\operatorname{span}(\log(D_n\cap V))$，上面已证明它是幂零李子代数。该序列递增，因 $L(G)$ 有限维必稳定。其并包含 $\log V$ 中一组稠密点，因 $D_n$ 的并稠密且指数图为同胚，因此稳定值为全 $L(G)$。故 $L(G)$ 幂零。其单连通积分群是幂零 BCH 群，而连通的 $G$ 是该群的商，因此 $G$ 幂零。

这还给出题中所提示的中央一参数群：在稳定后的非平凡 $D_n\cap V$ 中挑范数最小的非单位元 $\gamma$，它与所有 $D_n\cap V$ 元素的交换子范数更小，故交换子为单位。取对数及线性张成，知 $\operatorname{Ad}\gamma$ 在 $L(G)$ 上恒等，故 $\log\gamma$ 中央。其指数一参数群满足所说相交性质。

---
