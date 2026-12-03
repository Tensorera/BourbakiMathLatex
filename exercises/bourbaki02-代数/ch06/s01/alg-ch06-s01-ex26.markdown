## 题面

证明理想 (X) 在多项式环 K[X, Y] （其中 K 是一个交换域）的理想幺半群中满足 VI 第 17 页命题 14 的条件 (P)，但不是极大的。

## 解答

在理想幺半群的反包含序中，条件 (P) 对 $(X)$ 断言：若 $\mathfrak a\mathfrak b\subseteq(X)$，则 $\mathfrak a\subseteq(X)$ 或 $\mathfrak b\subseteq(X)$。由于 $K[X,Y]/(X)\simeq K[Y]$ 是整环，若两理想均不包含于 $(X)$，各取一个在商中像非零的元素，其乘积的像也非零，矛盾。故 (P) 成立。按通常的理想包含关系，$(X)\subsetneq(X,Y)\subsetneq A$，所以它不是极大理想。在反包含序中它也不是极大元素，因为 $(X)\supsetneq(X^2)$。

---
