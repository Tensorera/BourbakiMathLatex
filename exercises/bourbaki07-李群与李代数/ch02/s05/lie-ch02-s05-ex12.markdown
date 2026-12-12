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

**(a)** 若 $(\operatorname{ad}x)^h=0$，则将 $(\operatorname{ad}\sum_{i\in J}x_i)^h$ 对所有 $J\subset\{1,\ldots,h\}$ 按 $(-1)^{h-|J|}$ 求和，恰保留每个变量都出现的项。这给出所求排列和为零。反过来令 $x_1=\cdots=x_h=x$，排列和为 $h!(\operatorname{ad}x)^h$，因 $h<p$ 可除以 $h!$。$h=0$ 时两条件均说恒等算子为零。

**(b)** 题设中的 $\Lambda_p(ax,by)=0$ 应对所有 $a,b\in k$ 成立。写为 $\sum_{r+s=p,\ r,s\ge1}a^r b^s\Lambda_p^{r,s}(x,y)$。固定 $b=1$，次数至多 $p-1$，而 $k$ 至少有 $p$ 个元素。值恒零迫使各向量系数全零（可取其有限维线性包的各坐标）。在 PBW 嵌入的结合代数中，双次数 $(p-1,1)$ 的项是 $\sum_{i=0}^{p-1}x^i y x^{p-1-i}$；因 $(-1)^j\binom{p-1}{j}=1$ 在特征 $p$ 成立，它恰等于 $(\operatorname{ad}x)^{p-1}(y)$。若 $\Lambda_p$ 对所有 $x,y$ 消失，当然也可对其任何标量倍使用这一结论。

**(c)** 在 $\operatorname{End}(\mathfrak g)$ 中，
$(\operatorname{ad}x+\operatorname{ad}y)^p-(\operatorname{ad}x)^p-(\operatorname{ad}y)^p=0$，
因为三项分别是题设为零的 $p$ 次幂。这正是 $\Lambda_p(\operatorname{ad}x,\operatorname{ad}y)$。将 (b) 用于 $\operatorname{ad}\mathfrak g\simeq\mathfrak g/\mathfrak c$，得到所需 Engel 条件。

**(d)** 群的指数恒等式立即给出受限滤过，且使齐次分次元的 $p$ 次映射为零。还须验证一般非齐次元同样如此。

取 $p$ 个自由字母 $x_1,\ldots,x_p$，赋任意正权 $\alpha_i$，并选代表映入 $G_{\alpha_i}$。从词 $W=(x_1\cdots x_p)^p$ 出发，依次对每个 $i$ 作替换 $V\mapsto V(V|_{x_i=1})^{-1}$。所得词 $W_*$ 在指数 $p$ 的群中恒为单位，且令任何一个字母为单位都使它变为单位（后续替换保持先前的这一性质）。故其模 $p$ Magnus 展开减 $1$ 的每个非零字都包含所有 $p$ 个字母。原 $W$ 的首普通次数为 $p$，分量是 $(x_1+\cdots+x_p)^p$；各次替换在第 $p$ 层恰减去令指定字母为零后的分量，因为非线性乘积都在更高次。于是 $W_*$ 在权 $\sum_i\alpha_i$ 的分量为
$$
\sum_{\sigma\in\mathfrak S_p}x_{\sigma(1)}\cdots x_{\sigma(p)}.
$$
这个结合多项式在特征 $p$ 恰等于 $\sum_{\tau\in\mathfrak S_{p-1}}(\operatorname{ad} x_{\tau(1)})\cdots(\operatorname{ad} x_{\tau(p-1)})(x_p)$。事实上展开右侧，对 $x_p$ 右边有 $j$ 个字母的任一字，系数为 $(-1)^j\binom{p-1}{j}=1$。

取对应这批迭代李括号的群交换子的乘积 $B$。其同权 Magnus 分量正是该多项式，且没有较小权的项。于是 $W_*B^{-1}$ 的正权分量严格高于 $\sum_i\alpha_i$。应用第 10 题 (b) 的加权判准，$B$ 在 $G$ 的该权分次项中等于 $W_*$ 的类，因而为零。这证明了上述排列和在任意由齐次元代入时为零；由多线性，同样对任意分次和成立。用 (a)，得到 $(p-1)$ 阶 Engel 条件。

最后，给上述结合排列和代入 $r$ 个 $x$ 与 $s$ 个 $y$，其中 $r,s\ge1$、$r+s=p$。结果是 $r!s!\Lambda_p^{r,s}(x,y)=0$，故 $\Lambda_p$ 恒零。由第 10 题的加法公式，整个 $p$ 映射为加法映射，既然它在齐次元上为零，便在整个直和上为零。

---
