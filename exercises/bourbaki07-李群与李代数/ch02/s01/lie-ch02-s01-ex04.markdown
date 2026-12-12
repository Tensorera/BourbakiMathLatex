## 题面

**第 4 题**

令 $\mathbf{E}$ 为余交换双代数，令 $\mathbf{G}$ 为满足 $g \in \mathbf{E}$ 且 $\varepsilon(g) = 1$ 的 $c(g) = g \otimes g$ 所成的集合。证明 $\mathbf{G}$ 对乘法封闭，并证明当 $\mathbf{E}$ 有逆运算时它是一个群。证明，若 $\mathbf{K}$ 是域，则 $\mathbf{G}$ 的元素在 $\mathbf{K}$ 上线性无关。

## 解答

若 $g,h\in G$，由 $c,\varepsilon$ 保持乘法，有 $c(gh)=gh\otimes gh$、$\varepsilon(gh)=1$，且 $1\in G$。若有逆运算，$i(g)$ 是 $g$ 的双侧乘法逆元。因 $c,\varepsilon$ 是代数同态，$c(i(g))$ 是 $g\otimes g$ 的逆，等于 $i(g)\otimes i(g)$，且 $\varepsilon(i(g))=1$，故 $G$ 为群。

设 $K$ 为域。若有非平凡线性关系，取一组满足最短关系的互异元素 $g_1,\ldots,g_r$。它们都非零，故 $r\ge2$，且可写 $g_r=\sum_{j<r}a_jg_j$，其中 $a_j\ne0$、$g_1,\ldots,g_{r-1}$ 独立。施加余乘法后有
$$
\sum_{j<r}a_j g_j\otimes g_j
=\sum_{i,j<r}a_i a_jg_i\otimes g_j .
$$
这些基本张量线性无关，所以如果 $r-1\ge2$，不同指标的系数积不可能都为零。若 $r=2$，施加 $\varepsilon$ 给出 $a_1=1$，这又与 $g_1\ne g_2$ 矛盾。

---
