## 题面

a) 设 $\sum_{i,j} c_{ij} x_i \bar{x}_j$ （其中 $c_{ji} = \bar{c}_{ij}$ ）是一个非退化的正埃尔米特型，并且

$\Delta$ 是它的行列式；试证 $\Delta \leqslant c_{11}c_{22}\ldots c_{nn}$ （用该埃尔米特型的特征值表示 $\Delta$ 与诸 $c_{ii}$ ，并利用命题 2）。

b) 推出：若 $(a_{ij})$ 是以任意复数作为元素的 n 阶方阵，而 $\Delta$ 是它的行列式，则有（“阿达马不等式”）

$$
\left| \Delta \right| ^ {2} \leqslant \left(\sum_ {j = 1} ^ {n} \left| a _ {1 j} \right| ^ {2}\right) \left(\sum_ {j = 1} ^ {n} \left| a _ {2 j} \right| ^ {2}\right) \dots \left(\sum_ {j = 1} ^ {n} \left| a _ {n j} \right| ^ {2}\right)
$$

等号仅当右端诸项中有一项为零，或当对所有互异的指标 $h, k$

$$
a _ {h 1} \bar {a} _ {k 1} + a _ {h 2} \bar {a} _ {k 2} + \dots + a _ {h n} \bar {a} _ {k n} = 0
$$

（把矩阵 $(a_{ij})$ 乘以它的转置矩阵的共轭）。

## 解答

a) 酉对角化给出 $c_{ii}=\sum_j |u_{ij}|^2\lambda_j$，其中 $\lambda_j>0$ 是特征值。因酉矩阵的行列各自范数为 $1$，$(|u_{ij}|^2)$ 为双随机矩阵。由上一题，$\prod_i c_{ii}\ge\prod_j\lambda_j=\Delta$。若取等，每行参加加权的特征值须相等，这是对数严格凹性给出的条件。因此每一行只在一个特征值的特征子空间内有分量，等价于每个标准基向量都是该型矩阵的特征向量，亦即矩阵在标准基下为对角矩阵。反过来也显然取等。

b) 令 $C=AA^*$，则 $\det C=|\Delta|^2$，$c_{ii}$ 为第 $i$ 行的范数平方。若 $A$ 可逆，将 a) 用于 $C$，且其对角化条件恰为任意两行正交。若 $A$ 奇异，左端为零，此时取等恰为某行范数为零。这样两种取等情形全部得到。

---
