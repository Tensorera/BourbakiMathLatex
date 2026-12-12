## 题面

**第 8 题**

**(a)** 设 $\mathfrak{a}, \mathfrak{b}$ 是 $\mathfrak{a}$ 环 $\mathbf{A}$ 的两个互素理想。证明 $\mathfrak{a}: \mathfrak{b} = \mathfrak{a}$ ，$\mathfrak{b}: \mathfrak{a} = \mathfrak{b}$ 。若 $\mathfrak{c}$ 是 $\mathbf{A}$ 的理想且 $\mathfrak{ac} \subset \mathfrak{b}$ ，则 $\mathfrak{c} \subset \mathfrak{b}$ 。

**(b)** 设 p、q 是两个互不包含的素理想；则 p: q = p 且 q: p = q。在多项式环 A = K[X, Y] （其中 K 是域）中给出两个主素理想 p、q 的例子，使二者互不包含且不互素。

**(c)** 设 $a$ 是 A 中不是零因子的元素。证明若主理想 $p = Aa$ 是素的，则关系 $p = bc$ （关于 A 的两个理想 $b$ 、$c$ ）蕴含 $b = A$ 或 $c = A$ 。

## 解答

**(a)** 选 $a\in\mathfrak a,b\in\mathfrak b$ 使 $a+b=1$。若 $x\mathfrak b\subseteq\mathfrak a$，则 $x=ax+bx\in\mathfrak a$，故 $\mathfrak a:\mathfrak b=\mathfrak a$，反向包含由理想性得到。互换两者得另一个等式。若 $\mathfrak a\mathfrak c\subseteq\mathfrak b$，则 $\mathfrak c\subseteq\mathfrak b:\mathfrak a=\mathfrak b$。

**(b)** 取 $b\in\mathfrak q\setminus\mathfrak p$。若 $x\mathfrak q\subseteq\mathfrak p$，由 $xb\in\mathfrak p$ 和素性得 $x\in\mathfrak p$；反向显然。交换两者即得另式。取 $K[X,Y]$ 中的 $(X)$、$(Y)$；对各自取商得到整环，故两者均素，彼此不包含，但和为真理想 $(X,Y)$。

**(c)** 若 $\mathfrak b\mathfrak c=(a)=\mathfrak p$，由素性，至少一个因子包含于 $\mathfrak p$，而两者都包含 $\mathfrak p$。若 $\mathfrak b=\mathfrak p$，则 $a\in a\mathfrak c$，可写 $a=ac$，$c\in\mathfrak c$；消去非零因子 $a$ 得 $c=1$，故 $\mathfrak c=A$。若 $\mathfrak c=\mathfrak p$，互换两者即可。

---
