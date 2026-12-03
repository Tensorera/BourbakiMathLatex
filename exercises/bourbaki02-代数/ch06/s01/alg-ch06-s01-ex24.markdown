## 题面

设 A 是一个交换环，I 是 A 的所有理想组成的集合。则 $\mathfrak{a}(\mathfrak{b} + \mathfrak{c}) = \mathfrak{a}\mathfrak{b} + \mathfrak{a}\mathfrak{c}$ 对 I 中所有的 a、b、c 成立（I，第 107 页）；换言之，I 连同序关系 $a \supset b$ 与合成律 $(\mathfrak{a}, \mathfrak{b}) \mapsto \mathfrak{a}\mathfrak{b}$ 是一个半格序幺半群（VI，第 31 页，习题 13），I 中两个元素 a、b 的上确界为 $a \cap b$ ，它们的下确界为 $a + b$ 。

a) 设 K 为一个域，且 $A = K[X, Y]$ 为 K 上两个未定元的多项式环。

$$
\mathbf {a} = (\mathbf {X}), \mathbf {b} = (\mathbf {Y}), \mathbf {c} = (\mathbf {X} + \mathbf {Y})
$$

$$
\begin{array}{c} (\mathfrak {a} \cap \mathfrak {b}) + \mathfrak {c} \neq (\mathfrak {a} + \mathfrak {c}) \cap (\mathfrak {b} + \mathfrak {c}), \\ (\mathfrak {a} + \mathfrak {b}) \cap \mathfrak {b} \neq (\mathfrak {a} \cap \mathfrak {c}) + (\mathfrak {b} \cap \mathfrak {c}), \\ (\mathfrak {a} \cap \mathfrak {b}) (\mathfrak {a} + \mathfrak {b}) \neq (\mathfrak {a} (\mathfrak {a} + \mathfrak {b})) \cap (\mathfrak {b} (\mathfrak {a} + \mathfrak {b})). \end{array}
$$

b) 在环 A 中，1 是 X 与 Y 的一个最大公因子，但 $(\mathbf{X}) + (\mathbf{Y}) \neq \mathbf{A}$ 。

## 解答

**a)** $\mathfrak a\cap\mathfrak b=(XY)$，而 $\mathfrak a+\mathfrak c=\mathfrak b+\mathfrak c=(X,Y)$。第一式左边是 $(XY,X+Y)$，它不含 $X$，因为模掉 $(X+Y)$ 后 $XY$ 变为 $-X^2$；右边 $(X,Y)$ 含 $X$。

第二式按题面左边为 $\mathfrak b=(Y)$，而右边是 $(X(X+Y),Y(X+Y))$，其所有非零元素的最低次数至少为 $2$，故不含 $Y$。若左边第二个理想按对偶分配律读作 $\mathfrak c$，左边是 $(X+Y)$，仍不等于同一个右边。

第三式左边是 $(X^2Y,XY^2)$，不含 $XY$；右边是 $(X^2,XY)\cap(XY,Y^2)=(XY)$。确实两个理想分别由 $X$、$Y$ 整除，故交包含于 $(XY)$，而 $XY$ 在两者中。

**b)** $X,Y$ 在唯一分解整环 $K[X,Y]$ 中为非相伴素元，故 $1$ 是其最大公因子。和理想 $(X,Y)$ 包含于在 $(0,0)$ 消失的多项式组成的真理想，因此不等于 $A$。

---
