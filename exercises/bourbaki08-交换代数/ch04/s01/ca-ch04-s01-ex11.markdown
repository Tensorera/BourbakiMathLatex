## 题面

**第 11 题**

**(a)** 设 $\mathbf{A}$ 是 Noether 环，$\mathbf{E}$ 是 $\mathbf{A}$ -模。证明从 E 到乘积 $\prod_{p\in\text{Ass}(E)}E_p$ 的典范同态是单射（若 N 是这个同态的核，证明 $\text{Ass}(N)=\varnothing$ ）。

**(b)** 取 A 为域 K 上的多项式环 K[X,Y,Z]；设 $p_{1}=AX+AY$ ，$p_{2}=AX+AZ$ ，它们是素理想，又设 a 为理想 $p_{1}p_{2}$ 。集合 $\operatorname{Ass}(A/a)$ 由 $p_{1}$ 、$p_{2}$ 及极大理想 $m=p_{1}+p_{2}$ 组成；证明从 E=A/a 到 $E_{p_{1}}\times E_{p_{2}}$ 的典范同态不是单射。

## 解答

**(a)** 记典范映射的核为 $N$。若非零，由 Noether 性有 $\mathfrak p\in\operatorname{Ass}(N)$，亦属 $\operatorname{Ass}(E)$。取 $x\in N$ 使 $\operatorname{Ann}x=\mathfrak p$，则 $x/1\ne0$ 在 $E_\mathfrak p$ 中，因为没有 $\mathfrak p$ 外元素消去 $x$。这与 $x\in N$ 矛盾。

**(b)** $\mathfrak a=(X^2,XY,XZ,YZ)=(\mathfrak p_1\cap\mathfrak p_2)\cap\mathfrak m^2$；这是由三个相应准素理想组成的分解，两个 $\mathfrak p_i$ 为极小素，且 $\mathfrak m$ 为 $X+\mathfrak a$ 的零化子。因此确只有这三个伴随素理想。该类非零，却在两个局部化中消失：$Z\notin\mathfrak p_1$、$Y\notin\mathfrak p_2$，且 $ZX,YX\in\mathfrak a$，故它是所求非零核元。

---
