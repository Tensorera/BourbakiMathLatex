## 题面

设 $f$ 是紧空间 $\mathbf{X}$ 到紧空间 $\mathbf{Y}$ 中的连续映射，$\mathbf{V}$ 是 $\mathbf{X}$ 的开一致邻域，使得关系 $f(x) = f(y)$ 蕴含 $(x, y) \in \mathbf{V}$。证明存在一致邻域 $W$（$\mathbf{Y}$ 的），使关系 $(f(x), f(y)) \in W$ 蕴含 $(x, y) \in V$。

## 解答

$F=(f\times f)((X\times X)\setminus V)$ 是 $Y\times Y$ 的紧集，因而闭。若 $(y,y)\in F$，存在 $(x,x')\notin V$ 使 $f(x)=f(x')=y$，矛盾。故 $F$ 与对角线不交。取 $W=(Y\times Y)\setminus F$。它是对角线开邻域，因 $Y$ 紧而为邻近集。按定义，$(f(x),f(x'))\in W$ 时 $(x,x')\in V$。

---
