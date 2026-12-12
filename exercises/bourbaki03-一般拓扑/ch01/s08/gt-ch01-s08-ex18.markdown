## 题面

设 $X_{1}$，$X_{2}$ 是两个集合，$F_{i}$ 是 $X_{i}$ 上的滤子（i = 1, 2），f 是 $X_{1} \times X_{2}$ 到正则空间 Y 中的映射，使得对每个

$$
x _ {1} \in \mathrm{X} _ {1} \text { there   exists } \lim _ {x _ {2}, \mathfrak {F} _ {2}} f (x _ {1}, x _ {2}) = g (x _ {1}).
$$

证明：点 $a \in Y$ 是 $g$ 关于滤子 $\mathfrak{F}_1$ 的聚点，当且仅当任给一个邻域 $V$（$a$ 在 $Y$ 中的）和任一集 $\mathbf{A}_1 \in \mathfrak{F}_1$，存在 $x_1 \in \mathbf{A}_1$ 及 $\mathbf{A}_2 \in \mathfrak{F}_2$，使得 $f(\{x_1\} \times \mathbf{A}_2) \subset V$。

## 解答

若 $a$ 是聚点，给定 $V$ 和 $A_1$，取开邻域 $W\subset V$，选 $x_1\in A_1$ 使 $g(x_1)\in W$。按 $f(x_1,\cdot)$ 收敛到 $g(x_1)$，存在 $A_2\in\mathfrak F_2$ 使 $f(x_1,A_2)\subset W\subset V$。

反之给定邻域 $V$，取开邻域 $W$ 满足 $a\in W\subset\overline W\subset V$。对 $W,A_1$ 应用题设，得到 $f(x_1,A_2)\subset W$。由于横截序列所依的滤子收敛到 $g(x_1)$，且含有值落在 $W$ 的一项，$g(x_1)\in\overline W\subset V$。因 $A_1$ 任意，正是聚点条件。

---
