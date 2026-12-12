## 题面

**第 11 题**

设 A 是一个不必交换的环，$a, b$ 是 A 的两个双边理想且 $a + b = A$ 。证明 $a \cap b = ab + ba$ 。给出一个使 $a \cap b \neq ab$ 的例子（考虑一个域上的 2 阶下三角矩阵环）。

## 解答

取 $a_0\in\mathfrak a,b_0\in\mathfrak b$ 使 $a_0+b_0=1$。若 $x\in\mathfrak a\cap\mathfrak b$，则
$$
x=a_0x+b_0x\in\mathfrak a\mathfrak b+\mathfrak b\mathfrak a .
$$
反向包含由双边理想性质成立，故等号成立。

取 $A$ 为域 $k$ 上的 $2\times2$ 下三角矩阵环，令 $\mathfrak a=\ker(a\mapsto a_{22})$，$\mathfrak b=\ker(a\mapsto a_{11})$。这是两个双边理想，和为 $A$，且交为非零空间 $kE_{21}$。直接乘矩阵知 $\mathfrak a\mathfrak b=0$，故交不等于此积。

---
