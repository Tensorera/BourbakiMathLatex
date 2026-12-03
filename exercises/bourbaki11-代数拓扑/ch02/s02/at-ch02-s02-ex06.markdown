## 题面

设 $c$ 是一个自然整数。

**a)** 存在唯一的映射族 $\mathrm{R}_{c}\colon(\mathbf{N}^{*})^{c}\to\mathbf{N}^{*}$（$c\geqslant2$），满足下列性质：

**(i)** 若存在 i 使 $n_{i}=1$，则 $\mathrm{R}_{c}(n_{1},\ldots,n_{c})=1$；

**(ii)** 我们有 $\mathrm{R}_{2}(m,n)=\mathrm{R}_{2}(m-1,n)+\mathrm{R}_{2}(m,n-1)$（若 m 与 n 是 $\geqslant2$ 的整数）；

**(iii)** 若 $c \geqslant 3$，则有 $\mathrm{R}_c(n_1, \ldots, n_c) = \mathrm{R}_{c-1}(n_1, \ldots, n_{c-2}, \mathrm{R}_2(n_{c-1}, n_c))$（对所有 $(n_1, \ldots, n_c) \in \mathbf{N}^c$）。

**b)** 我们有 $\mathrm{R}_2(m,n) = \binom{m + n - 2}{m - 1}$（对每对整数 $(m,n)$，均 $\geqslant 1$）。

**c)** 对每个有限序列 $(n_{1},\ldots,n_{c})$（各项为 $\geqslant1$ 的自然整数）及每个自然整数 $R\geqslant1$，我们称性质 $\boldsymbol{R}(n_{1},\ldots,n_{c};\mathrm{R})$ 成立，如果对每个其顶点集 S 的基数 $\geqslant R$ 的完全图及其箭集 F 的每个分割 $P=(F_{1},\ldots,F_{c})$，存在整数 $i\in\{1,\ldots,c\}$ 及 S 的基数为 $n_{i}$ 的子集 A，使得连接 A 中两个元素的 G 的每条箭都属于 $F_{i}$。

证明性质 $\boldsymbol{R}(n_{1},\ldots,n_{c};\mathrm{R}_{c}(n_{1},\ldots,n_{c}))$。

**d)** 用 $\mathrm{R}(n_{1},\ldots,n_{c})$ 表示最小的整数 $R\geqslant1$，使得性质 $\boldsymbol{R}(n_{1},\ldots,n_{c};\mathrm{R})$ 成立（“Ramsey 数”）。

**e)** 我们有 $R(n,2)=n$（对每个整数 $n\geqslant2$）；又有 $R(3,3)=6$。

**f)** 证明 R(4,3) = 9。

计算 R(5, 5)；计算 R(6, 6)。

## 解答

---
