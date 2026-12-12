## 题面

**第 9 题**

第 4 节的约定除非另有说明均有效。

**(a)** 验证下列乘法表定义了维数分别为 3 和 4 的两个幂零李代数$\mathfrak{g}_3, \mathfrak{g}_4$：

$$
\mathfrak {g} _ {3}: \left[ x _ {1}, x _ {2} \right] = x _ {3}, \quad \left[ x _ {1}, x _ {3} \right] = \left[ x _ {2}, x _ {3} \right] = 0
$$

$$
\mathfrak {g} _ {4}: \left[ x _ {1}, x _ {2} \right] = x _ {3}, \quad \left[ x _ {1}, x _ {3} \right] = x _ {4}, \quad \left[ x _ {1}, x _ {4} \right] = \left[ x _ {2}, x _ {3} \right] = \left[ x _ {2}, x _ {4} \right] = \left[ x _ {3}, x _ {4} \right] = 0.
$$

**(b)** 证明$\mathfrak{g}_3$同构于$\mathfrak{n}(3, \mathbf{K})$，也同构于$\mathfrak{sl}(2, \mathbf{K})$；当$\mathbf{K}$的特征为 2 时上述结论成立。

**(c)** 令$\mathfrak{g}_1$为唯一的 1 维李代数。证明维数$\leqslant 4$的幂零李代数如下表所示：

$$
\text { dimension } 1: \mathfrak {g} _ {1}; \text { dimension } 2: (\mathfrak {g} _ {1}) ^ {2};
$$

维数 3: $(\mathfrak{g}_1)^3, \mathfrak{g}_3$ ; 维数 4: $(\mathfrak{g}_1)^4, \mathfrak{g}_3 \times \mathfrak{g}_1, \mathfrak{g}_4$ .

（使用习题 7 (c)。若$\mathfrak{g}$是幂零的且维数为 3，并且$\dim \mathcal{D}\mathfrak{g} = 1$，注意到$\mathcal{D}\mathfrak{g}$包含于$\mathfrak{g}$的中心，从而$\mathfrak{g} = \mathfrak{g}_3$。若 dim $\mathfrak{g} = 4$，dim $\mathcal{D}\mathfrak{g} = 1$，注意括号运算在$\mathfrak{g}$上定义了$\mathfrak{g} / \mathcal{D}\mathfrak{g}$上的交错双线性形式；该形式必然退化，因此存在子代数$\mathfrak{h}$，它是$\mathfrak{g}$的子代数且包含于$\mathfrak{g}$的中心，满足 dim $\mathfrak{h} = 1$且$\mathfrak{h}\cap \mathcal{D}\mathfrak{g} = \{0\}$，从而$\mathfrak{g} = \mathfrak{h}\times \mathfrak{g}_3$。若 dim $\mathfrak{g} = 4$，dim $\mathcal{D}\mathfrak{g} = 2$，则$\mathcal{D}\mathfrak{g}$为交换的；将定理 1 应用于$\mathcal{D}\mathfrak{g}$上$\operatorname{ad}_{\mathfrak{g}} x$的限制$(x\in \mathfrak{g})$，证明存在$\mathfrak{h}$的交换理想$\mathfrak{g}$，满足$\mathfrak{h}\supseteq \mathcal{D}\mathfrak{g}$且 dim $\mathfrak{h} = 3$；令$x\in \mathfrak{g},$，且$x\notin \mathfrak{h}$；选取$\mathfrak{h}$的一组基，使$\operatorname{ad}_{\mathfrak{g}}x$在$\mathfrak{h}$上的限制关于此基具有 Jordan 矩阵；于是$\mathfrak{g} = \mathfrak{g}_4$。

## 解答

**(a)** 两个表均由 $Kx_1$ 与交换理想 $\langle x_2,\ldots,x_n\rangle$ 的半直积构成，其中 $x_1$ 的作用是向后移一步的幂零算子，故是幂零李代数。

**(b)** 向严格上三角矩阵作 $x_1\mapsto E_{12},\ x_2\mapsto E_{23},\ x_3\mapsto E_{13}$，得到与 $\mathfrak n(3,K)$ 的同构。在特征二，$\mathfrak{sl}_2(K)$ 的基 $E_{12},E_{21},I$ 的唯一非零基本括号是 $[E_{12},E_{21}]=I$，故也与 $\mathfrak g_3$ 同构。

**(c)** 非交换时，第 7 题（c）给出 $\dim[\mathfrak g,\mathfrak g]\le\dim\mathfrak g-2$。若导出理想一维，因伴随作用幂零，它中心化全体。括号于是给商空间上一个非零交错双线性型，值在一维导出理想。维数三时商二维，取一对配对非零的向量，提升后得到 $\mathfrak g_3$。维数四时商三维，交错型的秩为二，取配对非零的一对及根空间的非零向量，提升根向量得额外的中心直和分量，故为 $\mathfrak g_3\times\mathfrak g_1$。

剩下维数四、导出理想 $\mathfrak d$ 二维的情形。$\mathfrak d$ 是交换的，因为任何二维幂零代数均交换。在 $\mathfrak d$ 上，$\operatorname{ad}\mathfrak g$ 可由 Engel 定理严格上三角化，故像维数至多一。其核包含 $\mathfrak d$，并有维数至少三。取核中包含 $\mathfrak d$ 的三维超平面 $\mathfrak h$；它是理想，且因中心化 $\mathfrak d$ 和 $\dim\mathfrak h/\mathfrak d=1$ 而交换。取 $x_1\notin\mathfrak h$，则 $\operatorname{ad}x_1|_{\mathfrak h}$ 幂零且像为二维 $\mathfrak d$，所以是一条长度三的 Jordan 链，给出 $\mathfrak g_4$。再加各维的交换代数便得到表中各项，零维时另有零代数。

---
