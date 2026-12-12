## 题面

**第 1 题**

设 A 为整闭 Noether 整环，V 为 A 的分式域上的有限秩向量空间。证明：若 $(\mathbf{M}_{\lambda})$ 是 V 中都包含同一个格 N 的自反格的任一族，则格 $M = \bigcap_{\lambda} M_{\lambda}$ 是自反的（考虑对偶格 $M_{\lambda}^{*}$）。

## 解答

把各对偶格嵌入 $V^*=\operatorname{Hom}_K(V,K)$。有
$$
\left(\sum_\lambda M_\lambda^*\right)^*
=\bigcap_\lambda (M_\lambda^*)^*
=\bigcap_\lambda M_\lambda.
$$
第一个等式是说向量与和模中每个泛函的配对属于 $A$，当且仅当它与各 $M_\lambda^*$ 中每个泛函的配对属于 $A$。和模位于 $N^*$ 之内并包含一个满秩格，因此由 Noether 性本身是格。任一格的对偶是自反的：若 $x$ 在所有高度一局部对偶格中，则它和原格的配对属于 $\bigcap_{\operatorname{ht}\mathfrak p=1}A_{\mathfrak p}=A$，故在原对偶格中。因此右侧自反。这里族取非空，使交确为格。

---
