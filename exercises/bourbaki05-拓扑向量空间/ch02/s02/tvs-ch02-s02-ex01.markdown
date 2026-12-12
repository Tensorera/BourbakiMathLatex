## 题面

向量空间 E 的子集 A 称为关于 0 的星形集，如果对每个 $x \in \mathbf{A}$ 以及每个 $\lambda$（$0 \leqslant \lambda < 1$），点 $\lambda x$ 都属于 A。设 A 是星形集，且对每个 $x \in \mathbf{A}$，存在 $\mu > 1$ 使 $\mu x \in \mathbf{A}$。证明：若对 A 的每一对点 $x, y$ 都有 $\frac{1}{2}(x + y) \in \mathbf{A}$，则 A 是凸的。给出一个非凸星形集 A 的例子，使 $\frac{1}{2}(\mathbf{A} + \mathbf{A}) \subset \mathbf{A}$。

## 解答

中点封闭性给出任意二进有理系数的凸组合仍在 $A$。给定 $x,y\in A$ 与 $0<t<1$，取 $\mu>1$ 使 $\mu x,\mu y\in A$，这可由题设和星形性做到。取充分接近 $t$ 的二进有理数 $s\in(0,1)$，使 $(1-t)/(1-s)<\mu,\ t/s<\mu$。星形性给出
$$
\frac{1-t}{1-s}x,\quad \frac ts y\in A.
$$
以 $1-s,s$ 为系数组合这两点，得到 $(1-t)x+ty\in A$。

反例取 $\mathbf R^2$ 中的 $A=\{(u,v):v<1\}\cup\{(u,1):u\in\mathbf Q\}$。从原点向其中任何点缩小严格小于 $1$ 的倍数，所得点的第二坐标都小于 $1$；两点的中点也仍在 $A$。但 $(0,1),(1,1)$ 之间第一坐标无理的点不在 $A$。

---
