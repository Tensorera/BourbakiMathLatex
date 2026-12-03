## 题面

设 A 为一个环， $x = (x_1, \ldots, x_n)$ 是 A 中的一个元素序列， $x$ 是理想 $\sum_{i} x_i$ A。设

$$
0 \rightarrow \mathbf {M} ^ {\prime} \stackrel {i} {\rightarrow} \mathbf {M} \rightarrow \mathbf {M} ^ {\prime \prime} \rightarrow 0
$$

是 A-模的一个正合列。假设序列 x 对 M 是完全切割的，且 A-模 $\mathrm{M}''/(x_{1}\mathrm{M}''+\cdots+x_{i-1}\mathrm{M}'')$ 关于 x-进拓扑是分离的（$1\leqslant i\leqslant n$ ）。证明以下条件等价：

α) 序列 x 对 M'' 是完全切割的。

β) 同态 $\bigoplus_{r} (\mathfrak{x}^{r} \, \mathrm{M}^{\prime}/\mathfrak{x}^{r+1} \, \mathrm{M}') \to \bigoplus_{r} (\mathfrak{x}^{r} \, \mathrm{M}/\mathfrak{x}^{r+1} \, \mathrm{M})$ （它由 $i$ 诱导）是单射。

$\gamma)$ 同态 $\mathbf{M}' / \mathfrak{x}\mathbf{M}' \to \mathbf{M} / \mathfrak{x}\mathbf{M}$ （它由 $i$ 诱导）是单射。

## 解答

记 $I=(x_1,\ldots,x_n)$。由于 Koszul 复形在每一次数是自由模，将给定短正合列张量后得同调长正合列，其中一段是
$$
0=H_1(x,M)\longrightarrow H_1(x,M'')\longrightarrow M'/IM'\longrightarrow M/IM .
$$
故 $\gamma$ 等价于 $H_1(x,M'')=0$。对 $M''$ 使用第 7 小节定理 1 的分离性判据，这又等价于 $\alpha$。

$\beta$ 的零次部分即 $\gamma$。反过来假设 $\gamma$。对任意模 $N$，第 7 小节的自然映射 $(N/IN)[X_1,\ldots,X_n]\to\operatorname{gr}_I N$ 满射；对完全切割的 $M$，该映射为同构。因 $\gamma$，从 $(M'/IM')[X_1,\ldots,X_n]$ 到 $(M/IM)[X_1,\ldots,X_n]$ 单射。由自然性，前者经 $\operatorname{gr}_I M'$ 到 $\operatorname{gr}_I M$ 的复合就是这单射再接同构。因为到 $\operatorname{gr}_I M'$ 的箭头满射，$\operatorname{gr}_I M'\to\operatorname{gr}_I M$ 必单射，得 $\beta$。

---
