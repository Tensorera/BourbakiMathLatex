## 题面

**第 5 题**

设 A 为整闭 Noether 整环，M 为有限生成 A-模。证明：若 a、b 是 A 的两个理想，则 A-模

$$
((a \mathbf {M}) \cap (\mathfrak {b} \mathbf {M})) / (a \cap \mathfrak {b}) \mathbf {M}
$$

是伪零的；给出一个使它不为零的例子。

## 解答

在任一高度一素理想处，两个局部化理想在离散赋值环中可比较。所以在该处
$$
(\mathfrak a M)\cap(\mathfrak b M)=(\mathfrak a\cap\mathfrak b)M.
$$
局部化保有限交，故所给有限生成商模在所有高度一素理想处为零，因而是伪零模。

取 $A=k[X,Y]$、$M=A/(X-Y)\simeq k[t]$、$\mathfrak a=(X)$、$\mathfrak b=(Y)$。分子在此同构下是 $(t)$，而 $\mathfrak a\cap\mathfrak b=(XY)$，分母是 $(t^2)$。商非零。

---
