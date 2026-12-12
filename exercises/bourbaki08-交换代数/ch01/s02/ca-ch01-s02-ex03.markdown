## 题面

**第 3 题**

设 A 是域 K 上两个未定元的多项式环 K[X, Y] 。

**(a)** 在 A 中考虑主理想 $\mathfrak{b} = (\mathbf{X}), \mathfrak{c} = (\mathbf{Y})$ ，它们是自由 A-模，且其交 $\mathfrak{b} \cap \mathfrak{c} = (\mathbf{XY})$ 也是自由的。证明 $\mathfrak{a} = \mathfrak{b} + \mathfrak{c}$ 不是平坦 A-模，尽管 $\mathfrak{a}$ 是无挠的（参看《代数学》第三章 §2 习题 4）。

**(b)** 在 A-模 $A^{2}$ 中，设 R 是由元素 $(x, -x)$ （其中 $x \in a$ ）组成的子模。在 A-模 $A^{2}/R$ 中，设 M、N 是 $A^{2}$ 的因子子模的像所成的子模；证明 M 与 N 都同构于 A，但 $M \cap N$ 不是平坦 A-模。

## 解答

**(a)** $\mathfrak a$ 是整环 $A$ 的子模，故无挠。在 $\mathfrak a\otimes_A\mathfrak a$ 中取 $z=X\otimes Y-Y\otimes X$。它在 $\mathfrak a\otimes_A A$ 中的像是 $XY-YX=0$，但其在
$$
(\mathfrak a/\mathfrak a^2)\otimes_K(\mathfrak a/\mathfrak a^2)
$$
中的像非零，因为 $X,Y$ 的类是两个独立基向量，交叉张量分别为两个不同的基向量。因此 $\mathfrak a\hookrightarrow A$ 张量后不单射，$\mathfrak a$ 不平坦。

**(b)** $R$ 与每个坐标因子的交为零，故两坐标因子各自等同于其像。若 $[(x,0)]=[(0,y)]$，则 $(x,-y)\in R$，即 $x=y\in\mathfrak a$；反之这些元素都给出交。故 $M\cap N\simeq\mathfrak a$，由 (a) 不平坦。

---
