## 题面

\* 证明：存在 $[-1, +1]$ 上的连续函数，在这个区间的每一点处有有限导数，这个导数等于 $\sin\left(\frac{1}{\sin 1/x}\right)$（在每一点 $x$ 处，只要 x 异于 $1/n\pi$（$n$ 为整数 $\neq 0$）且异于 0）。（在 $x = 1/n\pi$ 的邻域内作变量替换 $x = \frac{1}{n\pi + \operatorname{Arc} \sin u}$ 并利用习题 7；借助同样的变量替换证明，存在一个常数 $a > 0$（与 $n$ 无关），使得

$$
\left| \int_ {2 / (2 n + 1) \pi} ^ {2 / (2 n - 1) \pi} \sin \left(\frac {1}{\sin \frac {1}{x}}\right) d x \right| \leqslant \frac {a}{n ^ {3}};
$$

并由此断定，若令

$$
g (x) = \lim _ {\varepsilon \rightarrow 0} \int_ {\varepsilon} ^ {x} \sin \left(\frac {1}{\sin \frac {1}{t}}\right) d t,
$$

则 g 在点 x = 0 处有一个等于 0 的导数。）*

## 解答

---
