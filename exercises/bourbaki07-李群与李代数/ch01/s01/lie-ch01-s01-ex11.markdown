## 题面

**第 11 题**

设 $\mathfrak{g}$ 为一个李代数，$\mathfrak{h}$ 为 $\mathfrak{g}$ 的理想，且 $\mathcal{D}\mathfrak{h} = \mathfrak{h}$ 。证明 $\mathfrak{h}$ 是 $\mathfrak{g}$ 的特征理想。

## 解答

此处特征理想指在所有导子下不变。任取 $D\in\operatorname{Der}\mathfrak g$。对 $x,y\in\mathfrak h$，
$$
D[x,y]=[Dx,y]+[x,Dy]\in\mathfrak h
$$
由 $\mathfrak h$ 的理想性成立。既然 $\mathfrak h$ 由这些括号生成，便有 $D\mathfrak h\subseteq\mathfrak h$。

---
