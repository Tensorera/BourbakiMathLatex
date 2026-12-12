## 题面

**第 5 题**

设 $k$ 为一个域。置 $\mathbf{R} = k[[\mathrm{X},\mathrm{Y},\mathrm{Z}]]$，并考虑极大理想为 m 的局部环 $\mathbf{A} = \mathbf{R}/(\mathbf{XY},\mathbf{X}\mathbf{Z})$。证明有

$$
\mathrm{H} _ {\mathrm{A}} = (1 - \mathrm{T}) (1 - \mathrm{T} - \mathrm{T} ^ {2}) \mathrm{H} _ {\mathrm{R}} = 1 + \sum_ {n \geqslant 1} (n + 2) \mathrm{T} ^ {n}.
$$

因此有 $\dim(A) = 2$、$\dim_k(m/m^2) = 3$ 及 $e_m(A) = 1$。（我们有 $H_A = P_G$，其中 $G = gr_m(A) = k[X, Y, Z]/(XY, XZ)$。我们将证明存在分次 H-模的正合序列

$$
0 \rightarrow \mathrm{H} (- 3) \rightarrow \mathrm{H} (- 2) \oplus \mathrm{H} (- 2) \rightarrow \mathrm{H} \rightarrow \mathrm{G} \rightarrow 0
$$

$\text{其中 } \mathrm{H} = k[\mathrm{X},\mathrm{Y},\mathrm{Z}].$

## 解答

因为生成理想由齐次单项式给出，初始理想就是 $(XY,XZ)$，故 $G=\operatorname{gr}_{\mathfrak m}A=H/(XY,XZ)$。映射 $H(-2)^2\to H$ 给 $(a,b)\mapsto X(Ya+Zb)$。若为零，由整性及 $Y,Z$ 互素，$a,b$ 必为 $(Z,-Y)$ 的同一多项式倍数。该对给 $H(-3)\to H(-2)^2$ 的单射，故所列分解正合。由 Euler 特征
$$
H_A=\frac{1-2T^2+T^3}{(1-T)^3}
=\frac{1-T-T^2}{(1-T)^2}
=1+\sum_{n\ge1}(n+2)T^n.
$$
极阶为 $2$，一次系数为 $3$，用 $(1-T)^2$ 归一后在 $T=1$ 的值为 $1$，分别得到维数、嵌入维数与重数。

---
