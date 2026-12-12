## 题面

**第 27 题**

设 A 为整闭但非完全整闭的整环，K 为其分式域；设 $a \neq 0$ 为 A 的一个不可逆元素，对它存在 A 中的 $d \neq 0$ 使 $da^{-n} \in A$（对每个整数 $n \geqslant 0$）。

证明在形式幂级数域 $\mathbf{K}((\mathbf{X}))$ 中存在一个形式幂级数 $\sum_{k=1}^{\infty} u_k \mathbf{X}^k = f(\mathbf{X})$，满足方程

$$
(f (\mathbf {X})) ^ {2} - a f (\mathbf {X}) + \mathbf {X} = 0,
$$

从而它在 A[[X]] 上整，属于 A[[X]] 的分式域但不属于 A[[X]]，故 A[[X]] 不是整闭的。

## 解答

方程等价于 $f=a^{-1}X+a^{-1}f^2$。在 $K[[X]]$ 中递归取
$$
u_1=a^{-1},\qquad u_k=a^{-1}\sum_{i=1}^{k-1}u_i u_{k-i}\quad(k\ge2).
$$
这给出所求方程，且由归纳 $u_k=c_k a^{-(2k-1)}$，其中 $c_k$ 为整数在 $A$ 中的像（$c_1=1$，随后按同样的卷积递推）。故假设的同一个 $d$ 使 $du_k\in A$ 对所有 $k$ 成立，因而 $df\in A[[X]]$，即 $f\in\operatorname{Frac}(A[[X]])$。原方程首一，故 $f$ 在 $A[[X]]$ 上整；但 $u_1=a^{-1}\notin A$，所以 $f\notin A[[X]]$，由此得到非整闭性。

---
