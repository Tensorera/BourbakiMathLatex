## 题面

设 G 是一个群，H 是 G 的子群，且 G/H 是 G 中（模 H 的）左陪集的集合。设 $r: \mathrm{G} / \mathrm{H} \to \mathrm{G}$ 是与典范投影 $\mathrm{G} \to \mathrm{G} / \mathrm{H}$ 相关联的一个截面。则对所有 $\mathbf{X} \in \mathrm{G} / \mathrm{H}$，有 $\mathbf{X} = r(\mathbf{X})$（模 H）。在 G/H 上通过令 $\mathbf{X} \top \mathbf{Y} = r(\mathbf{X})r(\mathbf{Y})$（模 H）定义一个内部合成律。

(a) 证明对所有 X 有 $X \top H = X$，且在律 $\top$ 下每个左平移都是双射。若 $G'$ 是 G 的由诸元素 $r(X)$ 组成的集合所生成的子群，且 $H' = H \cap G'$，则由映射 r 在 $G'/H'$ 上类似地定义的内部合成律在该集合上确定了一个结构，它与 G/H 上由律 $\top$ 所确定的结构同构。

(b) 为使律 $\top$ 是结合的，必要且充分的是 $\mathbf{H}'$ 为 $\mathbf{G}'$ 的正规子群；这时由 $\top$ 确定的结构同构于商群 $\mathbf{G}' / \mathbf{H}'$ 的结构（为看出该条件是充分的，首先借助 §4 习题 2(a) 证明：若 $\top$ 是结合的，则它在 $\mathbf{G} / \mathbf{H}$ 上确定一个群结构；记 $\mathbf{K}$ 为 $\mathbf{G}'$ 的包含于 $\mathbf{H}'$ 中的最大正规子群，再利用 $\top$ 的结合性条件证明 $(r(\mathbf{X} \top \mathbf{Y}))^{-1} r(\mathbf{X}) r(\mathbf{Y}) \in \mathbf{K}$ 对所有 $\mathbf{X}, \mathbf{Y}$ 成立；由此推出映射 $\mathbf{X} \mapsto r(\mathbf{X})$（模 $\mathbf{K}$）是群 $\mathbf{G} / \mathbf{H}$（带律 $\top$）到商群 $\mathbf{G}' / \mathbf{K}$ 上的一个同构；由此得出 $\mathbf{H}' = \mathbf{K}$，为此注意 $\mathbf{H}'$ 是模 $\mathbf{K}$ 的若干陪集之并。）

(c) 反之，假设在集合 E 上给定一个内部合成律 $\top$，使得每个左平移都是双射，且存在 $e \in \mathbf{E}$ 使 $x \top e = x$ 对所有 $x \in \mathbf{E}$ 成立。设 $\Gamma$ 为 E 的由诸左平移 $\gamma_x$ 生成的置换群，$\Delta$ 为 $\Gamma$ 中使 $e$ 不变的置换所成的子群；证明对模 $\Delta$ 的每一个左陪集 X，恰好有一个元素 $x \in \mathbf{E}$ 使得 $\gamma_x \in \mathbf{X}$；若记 $r(\mathbf{X}) = \gamma_x$，则映射 $x \mapsto \gamma_x$ 是带律 $\top$ 的集合 E 到集合 $\Gamma / \Delta$ （带律 $(\mathbf{X}, \mathbf{Y}) \mapsto r(\mathbf{X})r(\mathbf{Y})$（模 $\Delta$））上的一个同构。

## 解答

**(a)** 以 $L_X$ 表示左平移。由于 $r(Y)H=Y$，$L_X(Y)=r(X)Y$ 是 $r(X)$ 在左陪集上的作用，故为双射。特别地，$L_X(H)=r(X)H=X$。每个陪集 $X$ 都含有 $G'$ 的元素 $r(X)$。对 $g_1,g_2\in G'$，$g_1H=g_2H$ 当且仅当 $g_2^{-1}g_1\in H'=G'\cap H$。所以 $gH'\mapsto gH$ 给出双射 $G'/H'\to G/H$。在这双射下，可使用同一个代表元 $r(X)$，因而双射保持两边的合成律。

**(b)** 若 $H'\lhd G'$，则 (a) 中 $G'/H'$ 上的运算就是商群乘法，因此 $\top$ 结合。反过来，设 $\top$ 结合。令 $\lambda:G'\to\operatorname{Sym}(G/H)$ 为陪集作用，故 $\lambda(r(X))=L_X$。由结合性，

$$
L_XL_Y=L_{X\top Y}.
$$

因为 $X\top H=X$ 且 $L_X$ 可逆，这也给出 $L_H=1$。对任意 $X$，可由 $L_X$ 的满射性选 $Y$ 使 $X\top Y=H$，于是 $L_Y=L_X^{-1}$。因此所有 $L_X$ 构成一个群，恰为 $\lambda(G')$，因为 $G'$ 由 $r(X)$ 生成。这个群中只有 $L_H$ 固定 $H$，因为 $L_X(H)=X$。而 $\lambda(g)$ 固定 $H$ 恰当且仅当 $g\in H'$。因此 $H'=\ker\lambda$，故正规。应用 (a)，所得结构同构于商群 $G'/H'$。

**(c)** 左平移满足 $\gamma_x(e)=x$，故 $\Gamma$ 在 $E$ 上传递。两置换 $g,h\in\Gamma$ 有 $g\Delta=h\Delta$ 当且仅当 $g(e)=h(e)$，所以每个左陪集由这个像唯一标记。由于 $\gamma_x(e)=x$，陪集中恰有一个形如 $\gamma_x$ 的元素。于是 $x\mapsto\gamma_x\Delta$ 是双射。又 $\gamma_x\gamma_y(e)=\gamma_x(y)=x\top y=\gamma_{x\top y}(e)$，所以 $\gamma_x\gamma_y\Delta=\gamma_{x\top y}\Delta$。这表明双射保持题中两侧的合成律。

---
