## 题面

**第 4 题**

在矩阵环 $\mathbf{M}_{2}(\mathbf{Q})$ 中给出两个在 Z 上整的元素的例子，但它们的和与积都不在 Z 上整（考虑形如 $I + N$ 的矩阵，其中 N 幂零）。

## 解答

取
$$
P=I+\begin{pmatrix}0&1/2\\0&0\end{pmatrix},\qquad
Q=I+\begin{pmatrix}0&0\\1&0\end{pmatrix}.
$$
两者均被 $(T-1)^2$ 零化，故为整元。一个有理矩阵若在 $\mathbb Z$ 上整，其每个特征值是代数整数，故有理的特征多项式系数也都是整数。可是 $\det(P+Q)=7/2$，且 $\operatorname{Tr}(PQ)=5/2$，分别排除和与积的整性。

---
