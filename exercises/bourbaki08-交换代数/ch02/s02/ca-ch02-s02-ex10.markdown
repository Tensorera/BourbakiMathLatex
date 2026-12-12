## 题面

**第 10 题**

**(a)** 设 K 是交换域，A 是多项式环 K[X, Y] ，$p = (X)$ ，$q = (Y)$ ，S 是 $p \cup q$ 在 A 中的补集。证明 $p + q$ 关于 S 的饱和异于 p 的饱和与 q 的饱和之和。

**(b)** 设 K 是交换域，A 是多项式环 K[X, Y, Z] ，$\mathfrak{p} = (\mathbf{X}) + (\mathbf{Z})$ ，$\mathfrak{q} = (\mathbf{Y}) + (\mathbf{Z})$ ，S 是 $p \cup q$ 在 A 中的补集。证明 pq 关于 S 的饱和异于 p 的饱和与 q 的饱和之积。

## 解答

**(a)** 素理想 $\mathfrak p,\mathfrak q$ 都与 $S$ 不交，故都已经 $S$-饱和：若 $sx\in\mathfrak p$ 且 $s\in S$，则 $x\in\mathfrak p$，而 $\mathfrak q$ 同理。然而 $X+Y\in S\cap(\mathfrak p+\mathfrak q)$，所以和的饱和包含 $1$，等于全环。原和 $(X,Y)$ 是真理想，故两者不同。

**(b)** 同理，两个素理想各自已饱和，$\mathfrak p\mathfrak q=(XY,XZ,YZ,Z^2)$。$Z$ 不在该积中（所有生成元次数为二），但 $X+Y\in S$ 且 $(X+Y)Z\in\mathfrak p\mathfrak q$，所以 $Z$ 属于积的饱和。

---
