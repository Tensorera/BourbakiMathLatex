## 题面

**第 8 题**

在习题 1 至 27 中，p 表示一个固定的素数。若 A 是一个环，则维特向量环 W(A) 指的是依附于素数 p 的那个维特向量环。

设 A 是一个环，$\xi$ 是 A 中满足 $\sum_{i=0}^{p-1} \xi^i = 0$ 的元素。于是在 W(A) 中有等式

$$
\mathrm{V} _ {\mathbf {A}} (\mathbf {1}) = \sum_ {i = 0} ^ {p - 1} \tau_ {\mathbf {A}} (\xi^ {i}).
$$

由此推出，若 A 的特征为 p，则有

$$
\mathrm{V} _ {\mathrm{A}} \circ \mathrm{F} _ {\mathrm{A}} (\boldsymbol {a}) = p. \boldsymbol {a} \quad \text { for all } \quad \boldsymbol {a} \in \mathrm{W} (\mathrm{A}).
$$

## 解答

在泛环 $B=\mathbf Z[X]/(1+X+\cdots+X^{p-1})$ 中，令 $\zeta$ 为 $X$ 的类。$B$ 是无整数挠的，且 $\zeta^p=1$。因此 $\sum_{i=0}^{p-1}\tau(\zeta^i)$ 的第零鬼分量为零，所有更高鬼分量为 $p$。这正是 $V(1)$ 的鬼分量，故相等，再通过 $\zeta\mapsto\xi$ 特化到任意 $A$。

若 $\operatorname{char}A=p$，可取 $\xi=1$，得 $V(1)=p\,1_{W(A)}$。由关系 $aV(b)=V(F(a)b)$（在无 $p$-挠的泛环比较鬼分量，然后特化），取 $b=1$ 即 $V(F(a))=pa$。

---
