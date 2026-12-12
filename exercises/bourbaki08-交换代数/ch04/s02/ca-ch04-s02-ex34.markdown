## 题面

**第 34 题**

在交换环 A 中，若对 A 的每对理想 b, c，关系 $b \cap c \subset a$ 蕴涵 $b \subset a$ 或 $c \subset a$ ，则称理想 a 为拟素的；每个素理想都是拟素的，每个拟素理想都是不可约的。若中国剩余定理在 A 中成立，证明每个不可约理想都是拟素的（《代数》，第 VI 章，§1，习题 25）。

## 解答

若 $\mathfrak a$ 为素，且 $\mathfrak b\cap\mathfrak c\subseteq\mathfrak a$，则 $\mathfrak b\mathfrak c\subseteq\mathfrak a$，故至少一个包含于 $\mathfrak a$。若 $\mathfrak a$ 拟素且写成两个更大理想的交，定义立即给其中一个等于 $\mathfrak a$，故不可约。

本题引用的是任意两两相容的有限个同余可以同时求解的广义中国剩余定理。由它得到
$$
(\mathfrak a+\mathfrak b)\cap(\mathfrak a+\mathfrak c)
=\mathfrak a+(\mathfrak b\cap\mathfrak c).
$$
确实，若 $x$ 在左端，同余 $y\equiv x\bmod\mathfrak a$、$y\equiv0\bmod\mathfrak b$、$y\equiv0\bmod\mathfrak c$ 两两相容，解 $y$ 即给出右端表示。若 $\mathfrak b\cap\mathfrak c\subseteq\mathfrak a$，上述两大理想的交为 $\mathfrak a$，由不可约性一项等于 $\mathfrak a$，故拟素。若仅用两两互素时的普通中国剩余定理，结论不成立，例如 $(X,Y^2)$ 在 $k[X,Y]$ 中不可约（商为 $k[Y]/Y^2$），而 $(Y)\cap(X+Y)=(Y(X+Y))\subseteq(X,Y^2)$，两因子均不包含于它。

---
