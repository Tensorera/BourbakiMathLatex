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

**a–b)** 二元函数由边界和按 $m+n$ 归纳唯一确定；Pascal 恒等式给出 $\binom{m+n-2}{m-1}$。再按 $c$ 用 (iii) 唯一递归。某个参数为 $1$ 时，无论它参与最后两项的合并与否，最终递归值为 $1$，所以兼容 (i)。

**c)** 按经典 Ramsey 数的约定给无向边染色，即一条边的两反向箭同色。若允许独立给箭染色，按顶点全序将每个正向箭染红、反向染蓝，连两点都不可能满足题面双向同色。以下均为经典染法。

二色时固定顶点，红色邻点若至少 $R_2(m-1,n)$，归纳给蓝色 $n$ 团，或红色 $m-1$ 团加原点变为红色 $m$ 团。否则蓝色邻点至少 $R_2(m,n-1)$，处理对称。边界 $1$ 显然。多色时先把最后两色合并，用 $c-1$ 色的界；得到末色的团时，再在其中对最后两色用二色结论。

**d–e)** 上述有限上界保证最小整数存在。没有蓝色两点团就所有边红色，给 $R(n,2)=n$；下界由 $n-1$ 个顶点取得。$R_2(3,3)=6$，五边圈及其补都是五边圈，将它们分别染色没有单色三角形，所以 $R(3,3)=6$。

**f)** 在八边圈上加四条对径边，得到无三角形图（对径边两两不相连，单条也不能和两条原边成三角）。八边圈大小四的独立集只能是交替的两种选法，它们都含对径边；故此图没有独立四点，给下界 $9$。反向，若九点无三角形图没有独立四点，则任何顶点次数至多三。若有顶点次数至多二，在它的至少六个其他非邻点中用 $R(3,3)=6$，取独立三点，再加入原顶点矛盾。故每点次数三，次数和 $27$ 为奇，与握手定理矛盾。

后两个精确值仍未确定。Radziszowski 的 2026 年第 18 次综述表 Ia–Ib 给出 $43\le R(5,5)\le46$ 与 $102\le R(6,6)\le160$。其中 $R(5,5)\le46$ 有 Angeltveit 与 McKay 的正式论文。[Small Ramsey Numbers，第 18 版](https://www.combinatorics.org/ojs/index.php/eljc/article/view/DS1)；[Angeltveit 与 McKay，R(5,5) ≤ 46](https://onlinelibrary.wiley.com/doi/10.1002/jgt.70029)。

---
