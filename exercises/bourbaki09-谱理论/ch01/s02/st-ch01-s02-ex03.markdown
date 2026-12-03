## 题面

设 G 为等于其导出子群的群（A，I，第 67 页）。对每个 $g \in G$，用 $\ell(g)$ 表示满足下列条件的最小整数 $k \geqslant 0$：存在数对 $(a_{1}, b_{1}), \ldots, (a_{k}, b_{k})$（取自 $G \times G$），使 $g = [a_{1}, b_{1}] \cdots [a_{k}, b_{k}]$。

**a)** 映射 $\ell$ 是 G 上的一个度量。

**b)** 对每个 $g \in \mathbf{G}$，极限

$$
\operatorname{lsc} (g) = \lim _ {n \to + \infty} \frac {\ell (g ^ {n})}{n}
$$

存在，称为 g 的稳定换位子长度。

**c)** 设 S 为一个集合，$\mathrm{G} = \mathrm{D}(\mathrm{F}(\mathrm{S}))$ 为由 S 生成的自由群的导出子群。群 G 等于其导出子群，且对每个 $g \in G$，$g \neq e$，有 $\operatorname{lsc}(g) \geqslant 1/2$。存在 $g \in G$ 使 $\operatorname{lsc}(g) = 1/2$。

## 解答

a) 将 $d(g,h)=\ell(g^{-1}h)$ 作为度量。空积只表示单位元，交换子之逆仍是交换子，两个乘积串接给次可加性，故满足度量公理。共轭也保持换位子集合，故为双不变度量。

b) $\ell(g^{n+m})\le\ell(g^n)+\ell(g^m)$；Fekete 引理给极限，并等于 $\inf_{n\ge1}\ell(g^n)/n$。

c) 字面上 $D(F(S))$ 并不完美：当 $|S|\ge2$，它由 Nielsen–Schreier 定理是非平凡自由群，而任何非平凡自由群的交换化都非零；若 $|S|\le1$，它是平凡群，亦无非平凡等号例。正确读法是对 $g\in D(F(S))$ 用在环境自由群 $F(S)$ 中的换位子长度。任一非平凡元素的稳定长度至少 $1/2$ 是 Duncan–Howie 的自由群换位子长度间隙定理。[Duncan–Howie 原论文](https://researchportal.hw.ac.uk/en/publications/the-genus-problem-for-one-relator-products-of-locally-indicable-g/)

对两个不同自由生成元 $a,b$ 的 $g=[a,b]$，用一孔环面的奇次数 $n$ 连通覆叠证明上界。取两个环的单值置换 $j\mapsto j+1$、$j\mapsto-j$ 于 $\mathbb Z/n\mathbb Z$，其交换子是平移两步，因 $n$ 奇为一圈。第一置换传递故覆叠连通，边界只有一条且映到 $g^n$。Euler 特征为 $-n$，故覆叠面属为 $(n+1)/2$，其边界字是该数目的换位子之积。于是 $\ell(g^n)\le(n+1)/2$ 对奇数 $n$ 成立。结合下界即等于 $1/2$。

---
