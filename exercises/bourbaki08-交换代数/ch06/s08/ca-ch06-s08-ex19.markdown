## 题面

**第 19 题**

设 K 为带有赋值 v 的 Hensel 域。令 E 为 K 上的有限维向量空间，Q 为 E 上的非退化二次型，且关系 $Q(x) = 0$ 蕴含 x = 0。令

$$
\Phi (x, y) = \mathrm{Q} (x + y) - \mathrm{Q} (x) - \mathrm{Q} (y)
$$

为相伴的双线性型。证明 $2v(\Phi(x,y)) \geqslant v(Q(x)) + v(Q(y))$；推出

$$
v (\mathrm{Q} (x + y)) \geqslant \inf (v (\mathrm{Q} (x)), v (\mathrm{Q} (y))).
$$

## 解答

若 $x=0$ 或 $y=0$ 结论显然。若 $y=ax$，则 $\Phi(x,y)=2aQ(x)$，故所求第一不等式由 $v(2)\ge0$ 得出（特征二时左边为 $+\infty$）。设 $x,y$ 独立。若 $2v(\Phi(x,y))<v(Q(x))+v(Q(y))$，记 $b=\Phi(x,y)\ne0$，作代换 $t=(Q(y)/b)u$，则
\[
Q(tx+y)/Q(y)=1+u+\bigl(Q(x)Q(y)/b^2\bigr)u^2.
\]
二次项系数的值严格为正，约化有单根 $-1$。Hensel 引理得一个根，令 $tx+y$ 成为非零的各向同性向量，矛盾。故第一不等式成立。它蕴含 $v(\Phi(x,y))\ge\min(v(Q(x)),v(Q(y)))$；对 $Q(x+y)=Q(x)+Q(y)+\Phi(x,y)$ 施用超度量不等式即得第二式。

---
