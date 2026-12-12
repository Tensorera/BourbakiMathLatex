## 题面

**第 5 题** ¶

设 G 是 Hausdorff 拓扑群, H 是 G 的闭子群, $\pi$ 是从 G 到 G/H 的典范映射. 假设 H 是有限维实李群. 则 G/H 中 $\pi(e)$ 的某个邻域 U 上存在连续映射 $\sigma$ 到 G, 使 $\pi \circ \sigma = \mathrm{Id}_{\mathrm{U}}$. (令 $\rho$ 为 H 在 $\mathbf{GL}(n,\mathbf{R})$ 上的解析线性表示, 它是局部同胚 (§ 6, 定理 1 的推论). 令 f 为 G 上满足 $f$$\geqslant 0$ 的连续函数, 在 e 处等于 1, 并在 e 的某个充分小邻域外为零. 令 $e$$e$$ds$ 为 H 的左 Haar 测度. 对 $x \in G$, 记

$$
g (x) = \int f (x s) \rho (s) ^ {- 1} d s \in \mathbf {M} _ {n} (\mathbf {R}).
$$

于是对 $g(xt) = g(x)\varphi(t)$$x \in G$ 和 $t \in H$ 有 . 若 V 足够小,

$$
g (x) \in \mathbf {G L} (n, \mathbf {R})
$$

当 x 充分接近 e 时, $x$. 最后使用如下事实: 要证明的定理对 $e$$\mathbf{GL}(n, \mathbf{R})$ 和 $\varphi(\mathbf{H})$ 在局部成立.

## 解答

只需 $H$ 在单位附近的一个忠实微分表示，而不必假设 $H$ 有全局局部忠实的线性表示。由 Ado 定理，$L(H)$ 可嵌入 $\mathfrak{gl}_n(\mathbb R)$；积分为一个局部表示 $r$，它把 $H$ 的单位邻域嵌入为 $\mathrm{GL}_n(\mathbb R)$ 的李子群芽。

选 $G$ 上的非负连续函数 $f$，$f(1)=1$，支撑在一个小单位邻域内。Hausdorff 拓扑群的完全正则性保证可作此选取。可使支撑与 $H$ 相交在 $r$ 定义域内的一个相对紧邻域里，并令 $r(s)^{-1}$ 在其上足够靠近 $I$。再选 $x$ 的小单位邻域 $W$，使所有满足 $f(xs)\ne0$ 的 $s\in H$ 均落在同一个紧子集内，且这个紧集仍在 $r$ 域内（选支撑和 $W$ 足够小）。令
$$
\gamma(x)=\int_H f(xs) r(s)^{-1}\,ds \quad(x\in W),
$$
积分只在上述紧集上取值，其余处可把被积函数视为零。这是连续的；在单位处，$f$ 的积分为正，归一化后所得矩阵接近 $I$，故 $\gamma(1)$ 可逆。缩小 $W$ 后所有 $\gamma(x)$ 可逆。若 $x,xt\in W$ 且 $t\in H$，则 $t$ 足够近单位；作左 Haar 换元 $s'=ts$，局部表示律给出 $\gamma(xt)=\gamma(x)r(t)$。所有出现的乘积都可由预先缩小邻域保证在局部表示域中。

取 $\mathrm{GL}_n(\mathbb R)$ 中通过 $\gamma(1)$ 并横截于 $\gamma(1)r(H)$ 局部片的子流形 $S$。逆函数定理使每个靠近 $\gamma(1)$ 的矩阵唯一表成 $b\,r(u)$，$b\in S$、$u$ 在 $H$ 的小邻域。写 $\gamma(x)=b(x)r(u(x))$；则因上述等变公式和分解唯一性，缩小 $W$ 后有 $u(xt)=u(x)t$。因此 $x\mapsto x u(x)^{-1}$ 在 $W$ 中属于同一右陪集的点上取相同值。商映射 $W\to\pi(W)$ 为开满射，故该映射唯一降为连续 $\sigma:\pi(W)\to G$，而它保持每个点的陪集，故 $\pi\sigma=1$。

---
