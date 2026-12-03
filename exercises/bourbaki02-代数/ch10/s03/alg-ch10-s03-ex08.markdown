## 题面

设 C 为一个交换环，E、F 为两个 C-模。证明有 $\lambda(E \otimes_{C} F) \geqslant \inf(\lambda(E), \lambda(F))$ 。

## 解答

原不等式在一般交换环上失败。令
$$
R=k[u,t_1,t_2,\ldots]/(u t_i:i\ge1),\qquad C=R[x],
$$
取 $E=C/(x)$、$F=C/(x-u)$。两个除子分别是多项式变量及首一一次式，故均为非零因子。两个模有长度一的有限自由分解，因而 $\lambda(E)=\lambda(F)=\infty$。

然而 $E\otimes_C F=C/(x,u)$。考察其有限表示中 $C^2\to C$ 的映射 $(a,b)\mapsto ax+bu$。其核通过 $(a,b)\mapsto b\bmod x$ 满射到 $\operatorname{Ann}_R(u)$：给定余类满足 $\bar b u=0$，则 $bu$ 可被 $x$ 整除，故可求 $a$。而 $\operatorname{Ann}_R(u)=(t_i:i\ge1)$，其模平方后有无穷多线性独立的 $t_i$，所以非有限生成。该核因此非有限生成，习题 6 b) 给出 $\lambda(E\otimes_C F)=1$。若例如 $E$ 或 $F$ 平坦，则自由分解的张量总复形正合，所给下界在该附加条件下成立。

---
