## 题面

**第 27 题**

**(a)** 设 A 是一个环，M 是一个有限生成的忠实 A-模。证明若 a、b 是 A 的两个理想且 aM = bM，则 a 与 b 的根相等（利用第 2 节命题 4 的推论 2）。

**(b)** 由 (a) 推出，若在整环 A 中 p 是一个有限生成的素理想，则 $p^{m} \neq p^{n}$ （对 $m \neq n$ ）。

**(c)** 设 K 是一个域，A 是两个未定元上的多项式环 K[X, Y] 。设 a 是理想 $AX^{4} + AX^{3}Y + AXY^{3} + AY^{4}$ ，b 是 A 的理想 $a + AX^{2}Y^{2}$ ；证明 $b \neq a$ 且 $b^{2} = a^{2}$ 。

## 解答

**(a)** 取 $a\in\mathfrak a$。则 $aM\subseteq\mathfrak bM$。对有限生成元 $m_1,\ldots,m_r$，可写 $am_i=\sum_j b_{ij}m_j$，$b_{ij}\in\mathfrak b$。将矩阵 $a\,1-(b_{ij})$ 的伴随矩阵用于这些关系，得其行列式湮灭所有 $m_i$，故由忠实性，该行列式为零。模 $\mathfrak b$ 后它等于 $a^r$，故 $a\in\sqrt{\mathfrak b}$。因此 $\sqrt{\mathfrak a}\subseteq\sqrt{\mathfrak b}$，互换两者得等号。

**(b)** 题面须排除零素理想；否则所有正次幂均为零。设 $\mathfrak p\ne0$。若 $\mathfrak p^m=\mathfrak p^n$ 且 $1\le m<n$，则夹逼给 $\mathfrak p^m=\mathfrak p^{m+1}$。在 $\mathfrak p$ 处局部化后，有限生成模 $\mathfrak p^m A_{\mathfrak p}$ 等于它与极大理想 $\mathfrak pA_{\mathfrak p}$ 的积，由 Nakayama 引理为零。可是在整环中非零理想的正次幂仍非零，而且局部化单射，矛盾。若 $m=0<n$，$A$ 与真理想 $\mathfrak p^n\subseteq\mathfrak p$ 显然不同。

**(c)** 生成 $\mathfrak a$ 的四个四次单项式遗漏了 $X^2Y^2$，且没有低次生成元，故它不在 $\mathfrak a$ 中，而 $\mathfrak b=(X,Y)^4$。$\mathfrak a$ 的四个生成元的 $Y$ 指数为 $0,1,3,4$；两个这种指数之和遍历 $0,\ldots,8$。因此 $\mathfrak a^2$ 包含所有八次单项式，正等于 $(X,Y)^8=\mathfrak b^2$。

---
