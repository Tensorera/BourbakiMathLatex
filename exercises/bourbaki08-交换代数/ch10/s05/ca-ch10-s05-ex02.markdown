## 题面

**第 2 题**

设 A 为正则局部环，I 为 A 的一个理想。

**a)** 若 ht(I) = 1，证明下列条件等价：

**(i)** 理想 I 是主理想；

**(ii)** A/I 是 Gorenstein 环；

**(iii)** A/I 是 Macaulay 环。

**b)** 假设 $ht(I)=2$。为使 A/I 是 Gorenstein 环，必须且只需理想 I 是完全割的（设 $(L,p)$ 为 I 的一个极小投射分解；注意 $L_{1}$ 的秩为 1，从而 $L_{0}$ 的秩为 2）。

**c)** 设 $k$ 为交换域；取 $A = k[[X,Y,Z]]$ 与 $I = (XY,YZ,ZX, X^2 - Y^2, Y^2 - Z^2)$。证明 $I$ 是一个高度为 3 的不完全割的理想，而 $A/I$ 是 Gorenstein 环。

## 解答

**a)** 正则局部环 $A$ 的每个有限模投射维数有限。若 $A/I$ Macaulay 且 $\operatorname{ht}I=1$，Auslander–Buchsbaum 给 $\operatorname{pd}(A/I)=1$，于是 $I$ 投射。局部有限投射模自由，且非零理想的分式域秩一，所以 $I$ 主。反之由非零元生成的商是正则环的超曲面，因而 Gorenstein；Gorenstein 蕴涵 Macaulay。

**b)** 若商 Gorenstein，则它 Macaulay，投射维数二。最小自由分解的末项 $F_2$ 的秩等于 $\operatorname{Ext}^2_A(A/I,A)$ 的最小生成数，因为对偶微分的系数在极大理想中。后者是商的典则模，Gorenstein 性使其自由秩一于 $A/I$，故 $\operatorname{rk}F_2=1$。在分式域上取交替秩，$\operatorname{rk}F_1=2$。所以 $I$ 由两个元素生成，且在 Macaulay 环中高度二等于深度二，故它们完全割。反向正则序列的 Koszul 对偶给典则模等于商，所以商 Gorenstein。

**c)** 商的基为 $1,x,y,z,t$，其中 $t=x^2=y^2=z^2$。次数二的五个关系独立（包括特征二），且所有次数至少三的单项式为零。乘 $x,y,z$ 可检出任一非零的一次分量，故 socle 为 $kt$，商为 Artin Gorenstein。原理想高度三，但其五个次数二初始式线性独立，所以最少需五个生成元，不能完全割。

---
