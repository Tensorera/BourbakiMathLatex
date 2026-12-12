## 题面

**第 2 题**

设 A 为一个维数为 1 的诺特局部环。则以下条件等价：

**a)** A 是正则的；

**b)** A 是整闭的；

**c)** A 是离散赋值环。

## 解答

一维 Noether 正则局部环为整环，且其极大理想由一个非零元生成；借助 Krull 交定理，每个非零元都是该生成元的幂乘一个单位，所以是离散赋值环。离散赋值环当然整闭。

反过来，设 $A$ 为一维整闭 Noether 局部整环。取 $0\ne a\in\mathfrak m$。因 $\sqrt{aA}=\mathfrak m$，存在最小的 $n$ 使 $\mathfrak m^n\subset aA$。取 $b\in\mathfrak m^{n-1}\setminus aA$，则 $t=b/a\notin A$ 而 $t\mathfrak m\subset A$。若 $t\mathfrak m\subset\mathfrak m$，有限生成忠实模 $\mathfrak m$ 的行列式技巧会推出 $t$ 整，从而 $t\in A$，矛盾。因此 $t\mathfrak m$ 含单位，等于 $A$，使 $\mathfrak m=t^{-1}A$ 为主理想。故 $A$ 正则。

---
