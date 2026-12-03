## 题面

设 $\top$ 是集合 E 上的一个合成律；设 A 为 E 的由这样的元素 $x$ 组成的子集：满足 $x \top (y \top z) = (x \top y) \top z$ （对一切 $y \in E$ , $z \in E$ ）；证明 A 是 E 的稳定子集，且 $\top$ 在 A 上诱导的律是结合的。

## 解答

任取 $a,b\in A$。对任意 $y,z\in E$，依次利用 $a,b,a,a$ 的定义性质，得到

$$
\begin{aligned}
(a\top b)\top(y\top z)
&=a\top\bigl(b\top(y\top z)\bigr)\\
&=a\top\bigl((b\top y)\top z\bigr)\\
&=\bigl(a\top(b\top y)\bigr)\top z\\
&=\bigl((a\top b)\top y\bigr)\top z.
\end{aligned}
$$

因而 $a\top b$ 也属于 $A$，所以 $A$ 是稳定子集。对 $x,y,z\in A$，结合等式直接由 $x\in A$ 得到，故诱导律是结合的。

---
