## 题面

**第 9 题**

设 E 是有限表示的左 A-模。

**(a)** 证明对右 A-模的每个族 $(\mathbf{F}_t)_{t \in I}$ ，典范同态 $\mathbf{E} \otimes_{\mathbf{A}} \left( \prod_{t \in I} \mathbf{F}_t \right) \to \prod_{t \in I} (\mathbf{E} \otimes_{\mathbf{A}} \mathbf{F}_t)$ （《代数学》第二章 §3 第 7 目）是双射。

**(b)** 设 $(G_{\alpha}, \phi_{\beta\alpha})$ 是左 A-模的一个归纳系；证明典范同态

$$
\varinjlim \operatorname{Hom} _ {\mathrm{A}} (\mathrm{E}, \mathrm{G} _ {\alpha}) \rightarrow \operatorname{Hom} _ {\mathrm{A}} (\mathrm{E}, \varinjlim \mathrm{G} _ {\alpha})
$$

是双射。

## 解答

**(a)** 按通常左右模记号把张量积写为 $F\otimes_AE$。取有限表示 $A^m\to A^n\to E\to0$。张量任一右模得到对应的余核列。把 $F$ 取为 $\prod_tF_t$ 时，对前两有限自由项，分量映射是将有限直和与积交换的同构。积保持这里的余核，因为同一族满射的积仍满射，因此余核的分量映射也为同构。

**(b)** 对有限表示施行 $\operatorname{Hom}_A(-,G)$，得到
$$
0\to\operatorname{Hom}_A(E,G)\to G^n\to G^m .
$$
过滤直极限保持核，并与有限次幂交换。用 $G=G_\alpha$ 取极限，所得核即 $\operatorname{Hom}_A(E,\varinjlim_\alpha G_\alpha)$，识别映射是所给典范同态。

---
