## 题面

设 K 是至少含有 3 个元素的交换域，A 是 K 上的一个代数，其基由单位元 1 和两个元素 $e_1, e_2$ 组成，使得 $e_1^2 = e_1, e_1e_2 = e_2, e_2e_1 = e_2^2 = 0$ ；令 $\mathbf{A}^0$ 为 A 的反代数。证明在 A 中存在元素 $x$ ，使得 $\operatorname{Tr}_{\mathbf{A} / \mathbf{K}}(x) \neq \operatorname{Tr}_{\mathbf{A}^0 / \mathbf{K}}(x)$ 且 $\mathbf{N}_{\mathbf{A} / \mathbf{K}}(x) \neq \mathbf{N}_{\mathbf{A}^0 / \mathbf{K}}(x)$ 。

## 解答

取 $x=1+te_1$，其中 $t\in K\setminus\{0,-1\}$，这由 $K$ 至少含三个元素保证。在基 $(1,e_1,e_2)$ 上，左乘 $e_1$ 将三个基向量分别变为 $e_1,e_1,e_2$，右乘则分别变为 $e_1,e_1,0$。因此左乘 $x$、右乘 $x$ 的矩阵均为三角矩阵，对角元分别为 $(1,1+t,1+t)$、$(1,1+t,1)$。反代数中左乘等于原代数中右乘，故两个迹之差为 $t\ne0$，两个范数（行列式）之差为 $t(1+t)\ne0$。

---
