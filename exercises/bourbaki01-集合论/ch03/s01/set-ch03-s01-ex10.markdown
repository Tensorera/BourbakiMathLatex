## 题面

设 E 和 F 是两个格。则从 E 到 F 的映射 f 是递增的，当且仅当

$$
f (\inf (x, y)) \leqslant \inf (f (x), f (y))
$$

对于所有 $x \in \mathbf{E}$ 以及所有 $y \in \mathbf{E}$ .

\* 给出一个递增映射 $f$ 的例子（从乘积有序集 $\mathbf{N} \times \mathbf{N}$ 到有序集 $\mathbf{N}$ 中），使得关系

$$
f (\inf (x, y)) = \inf (f (x, y))
$$

对至少一对 $(x, y) \in \mathbf{N} \times \mathbf{N}_{*}$ 来说为假。

## 解答

若 $f$ 递增，由 $x\wedge y\le x,y$ 得 $f(x\wedge y)\le f(x)\wedge f(y)$。反之若此不等式恒成立，则 $x\le y$ 时 $x\wedge y=x$，从而 $f(x)\le f(x)\wedge f(y)\le f(y)$，所以递增。取 $f(a,b)=a+b$，它在乘积序上递增。但 $x=(1,2),y=(2,1)$ 时，$f(x\wedge y)=2$，而 $f(x)\wedge f(y)=3$，故不保交。

---
