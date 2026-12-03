## 题面

给出一个例子，其中典范同态（21）（第 4 号）既不是单射也不是满射，尽管 $F_{2} = C$ , $E_{1} = C$ 以及 $E_{2}$ 和 $F_{1}$ 都是有限生成的 C-模（参见习题 2）。

## 解答

取 $C=\mathbb Z/4\mathbb Z$，$E_1=F_2=C$，$E_2=F_1=C/2C$。由 $C\otimes_C E_2\simeq E_2$ 与 $F_1\otimes_C C\simeq F_1$，（21）在这些识别下就是
$$
F_1\otimes_C E_2^*\to\operatorname{Hom}_C(E_2,F_1),
\qquad y\otimes f\mapsto(x\mapsto f(x)y).
$$
它与习题 2 的第一映射只差源的因子交换。源和目标均非零，但映射为零，故同时给出不单和不满的例子。

---
