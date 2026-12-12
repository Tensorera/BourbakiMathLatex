## 题面

**第 15 题**

设 A 为多项式环 Z[X, Y, T, U, V, W]，L 为自由 A-模 $A^{4}$，$(e_{i})_{1 \leq i \leq 4}$ 为其典范基，M 为 L 的由四个向量 $Xe_{1}$、$Ye_{2}$、$Te_{3} + Ue_{4}$、$Ve_{3} + We_{4}$ 生成的子模。证明

$$
\mathfrak {d} _ {1} (\mathrm{L} / \mathrm{M}) \mathfrak {d} _ {3} (\mathrm{L} / \mathrm{M}) \notin (\mathfrak {d} _ {2} (\mathrm{L} / \mathrm{M})) ^ {2}
$$

（与习题 14 (b) 比较）。

## 解答

按题给四列组成呈示矩阵，记 $I=(T,U,V,W)$、$D=TW-UV$、$J=(X,Y)$。这是两个单列对角块及一个二阶方块的直和。直接取各阶子式得
$$
d_3=J+I,\qquad
d_2=(XY)+JI+(D),\qquad
d_1=(XY)I+J(D).
$$
由此实际上有严格包含 $d_1d_3\subsetneq d_2^2$。展开左边，$(XY)IJ$、$(XY)I^2$、$JI(D)$ 分别包含于 $(XY)(JI)$、$(JI)^2$、$(JI)(D)$。剩下一项 $J^2(D)$ 也包含于 $(JI)^2$，因为 $D\in I^2$。这证明所述包含。另一方面 $X^2Y^2\in d_2^2$，但把 $T,U,V,W$ 置零后 $d_1d_3$ 的像为零，故 $X^2Y^2\notin d_1d_3$。所以若题面中的 $\notin$ 拟表示 $d_1d_3\not\subseteq d_2^2$，计算给出了反例；成立的是 $\not\supseteq$，即两者不相等。

---
