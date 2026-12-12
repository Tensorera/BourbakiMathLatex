## 题面

**第 5 题**

设 A 是 $\mathbf{GL}(3,\mathbf{R})$ 的闭子群，由矩阵 $(a_{ij})$ 组成，这些矩阵满足 $a_{ij}=0$（当 i> j 时）、$a_{ii}=1$（$1\leq i\leq3$）、$a_{12}\in \mathbf{Z}$、$a_{23}\in \mathbf{Z}$；令 $\theta\in \mathbf{R}-\mathbf{Q}$，并令 B 是 A 的子群，由矩阵 $(a_{ij})$ 组成，这些矩阵满足 $a_{12}=a_{23}=0$ 且 $a_{13}\in\theta\mathbf{Z}$，并令 G=A/B。

**a)** 证明 G 是一个维数为 1 的李群，且其李代数是紧的。

**b)** 证明 $\mathrm{C}(\mathrm{G}) = \overline{\mathrm{D}(\mathrm{G})} = \mathrm{G}_{0}$，并且 $G_{0}$ 是 G 的最大紧子群。

**c)** 证明 G 不是 $G_{0}$ 与任何子群的半直积。

## 解答

用 \((x,y,z)=(a_{12},a_{23},a_{13})\) 记元素，则乘法为
\((x,y,z)(x',y',z')=(x+x',y+y',z+z'+xy')\)。

a) \(B\) 是闭的离散中心子群，商仍为 Lie 群。其到离散 \(\mathbb Z^2\) 的投影的核为 \(\mathbb R/\theta\mathbb Z\)，连通且为圆群，于是恰为 \(G_0\)。故维数一且 Lie 代数交换，属于紧型。

b) 交换子为中心坐标 \(xy'-x'y\)。它对所有整数 \(x',y'\) 都模 \(\theta\mathbb Z\) 为零，仅当 \(x=y=0\)，因为 \(\theta\) 无理。故中心是 \(G_0\)。导群为 \(\mathbb Z\) 在 \(\mathbb R/\theta\mathbb Z\) 中的像（两个标准格元的交换子已给 \(1\)），无理性使它稠密，所以 \(\overline{D(G)}=G_0\)。任何紧子群在无挠离散群 \(\mathbb Z^2\) 中的像是平凡的，故包含于 \(G_0\)。

c) 如果有半直积补子群，它到 \(\mathbb Z^2\) 同构，因而交换。然而从补群取两个标准格元的提升，它们的交换子无论中心坐标如何，总是 \(1\bmod\theta\mathbb Z\)，非单位，矛盾。

---
