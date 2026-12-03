## 题面

律 $\top$ （在集合 $E$ 上）称为幂等的，如果 $E$ 的所有元素在该律下都是幂等的（第 4 号），即若 $x \top x = x$ 对一切 $x \in E$ 成立。证明，若律 $\top$ 在 $E$ 上是结合的、交换的且幂等的，则关系 $x \top y = y$ 是 $E$ 上的一个序关系；若记 $x \leqslant y$ ，则任意两个元素 $x, y$ （属于 $E$ ）都有一个最小上界（在该序关系下）等于 $x \top y$ 。试求其逆。

## 解答

定义 $x\leqslant y$ 当且仅当 $x\top y=y$。幂等性给出自反性。若 $x\leqslant y$ 且 $y\leqslant x$，则 $y=x\top y=y\top x=x$，所以反对称。若 $x\leqslant y$ 且 $y\leqslant z$，则

$$
x\top z=x\top(y\top z)=(x\top y)\top z=y\top z=z,
$$

所以传递。由结合律和幂等性，$x\top(x\top y)=x\top y$，故 $x\leqslant x\top y$，并由交换律同样有 $y\leqslant x\top y$。若 $z$ 是 $x,y$ 的共同上界，则 $(x\top y)\top z=x\top(y\top z)=x\top z=z$，所以 $x\top y\leqslant z$。因此 $x\top y$ 是两者的最小上界。

反过来，设 $E$ 是偏序集，每两个元素都有最小上界。定义 $x\top y=\sup\{x,y\}$。最小上界的唯一性给出交换性和幂等性。$z$ 是 $x\top y$ 与 $w$ 的共同上界，恰好当 $z$ 是 $x,y,w$ 的共同上界，因此 $(x\top y)\top w$ 是 $\{x,y,w\}$ 的最小上界。$x\top(y\top w)$ 也具有这一性质，于是两式相等。最后，$x\top y=y$ 当且仅当 $x\leqslant y$，所以由新律得到的序关系就是原偏序。

---
