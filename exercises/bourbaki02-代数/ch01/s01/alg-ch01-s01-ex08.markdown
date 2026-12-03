## 题面

设 $\top$ 是 E 上的一个结合律， $a$ 是 E 的一个元素；对一切 $x \in \mathrm{E}$ , $y \in \mathrm{E}$ ，我们记 $x \perp y = x \top a \top y$ ：证明律 $\bot$ 是结合的。

## 解答

由 $\top$ 的结合性，对任意 $x,y,z\in E$ 有

$$
(x\perp y)\perp z
=(x\top a\top y)\top a\top z
=x\top a\top(y\top a\top z)
=x\perp(y\perp z).
$$

因此 $\perp$ 是结合律。

---
