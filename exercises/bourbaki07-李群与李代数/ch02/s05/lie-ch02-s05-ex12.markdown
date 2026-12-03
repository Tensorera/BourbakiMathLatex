## 题面

**第 12 题**

在下列习题中，假设 §5 的假设和记号成立。F 表示自由群 $\mathrm{F}(\mathbf{X})$，g 表示从 F 到 Magnus 群 $\Gamma(\mathbf{X})$ 的唯一同态，满足 $g(x)=1+x$ 对所有 $x\in X$ 成立（参见~定理 1）。

令 g 是特征为 p > 0 的域 k 上的李代数。

**(a)** 令 $h$ 为满足 $\leqslant p - 1$ 的整数。$\mathfrak{g}$ 称为满足 Engel 的第 $h$ 条件，是指 $(\operatorname{ad} x)^h(y) = 0$ 对每个有序对 $(x, y)$（其元素属于 $\mathfrak{g}$）都成立。证明这等价于

$$
\sum_ {\sigma \in \mathfrak {S} _ {h}} \operatorname{ad} (x _ {\sigma (1)}) \circ \dots \circ \operatorname{ad} (x _ {\sigma (h)}) = 0
$$

当 $x_1, \ldots, x_h$ 属于 $\mathfrak{g}$ 时成立（将公式 $(\operatorname{ad} x)^h = 0$ 应用于 $x_i$ 的线性组合）。

**(b)** 令 $x, y$ 为 $\mathfrak{g}$ 中的元素，满足 $\Lambda_p(ax, by) = 0$，其中 $a, b$ 属于 $k$。证明若 $\Lambda_p^{r,s}$ 是 $\Lambda_p$ 的双齐次分量，且双次数为 $(r, s)$，则 $\Lambda_p^{r,s}(x, y) = 0$ 对每个有序对 $(r, s)$ 都成立。推出（取 $r = p - 1$、$s = 1$）$(\text{ad } x)^{p-1}(y) = 0$。特别地，若 $\Lambda_p(x, y) = 0$，其中 $x, y$ 属于 $\mathfrak{g}$，则李代数 $\mathfrak{g}$ 满足 Engel 的第 $(p - 1)$ 条件。

**(c)** 令 $\mathfrak{c}$ 为 $\mathfrak{g}$ 的中心。假设 $(\operatorname{ad} x)^p = 0$ 对所有 $x \in \mathfrak{g}$ 都成立。证明 $\mathfrak{g} / \mathfrak{c}$ 满足 Engel 的第 $(p - 1)$ 条件。（证明 $\Lambda_p(\operatorname{ad} x, \operatorname{ad} y) = 0$ 对 $x, y$ 属于 $\mathfrak{g}$ 成立，并将 $(b)$ 应用于李代数 $\operatorname{ad} \mathfrak{g} = \mathfrak{g} / c$。）

**(d)** 令 G 是满足 $x^{p}=1$ 对所有 $x\in G$ 成立的群，令 $(\mathrm{G}_{\alpha})$ 是 G 的实中心滤过。滤过 $(\mathrm{G}_{\alpha})$ 是受限的（习题 10），而 $\mathrm{gr}(\mathrm{G})$ 是 p-映射为零的李 p-代数。推出 $\mathrm{gr}(\mathrm{G})$ 满足 Engel 的第 $(p-1)$ 条件。†

## 解答

---
