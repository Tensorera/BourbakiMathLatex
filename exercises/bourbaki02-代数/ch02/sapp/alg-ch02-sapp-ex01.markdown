## 题面

设 A 是一个伪环，M 是 A 上的一个左伪模，使得对所有 $z \neq 0$ （在 M 中），有 $z \in Az$ 。证明若 x, y 是 M 的两个元素，使得在 A 中 $\text{Ann}(x) \subset \text{Ann}(y)$ ，则存在 M 的一个自同态 u，使得 $u(x) = y$ （证明关系 bx = ax（对 A 中的 a, b）蕴含 by = ay）。

## 解答

英文原书也写成 $M$ 的自同态。按字面不成立。取 $A=\mathbb Z$、$M=\mathbb Z\oplus\mathbb Z/2\mathbb Z$，$x=(2,0)$、$y=(0,1)$。所有元素均满足 $z\in Az$，且 $\operatorname{Ann}(x)=0\subsetneq2\mathbb Z=\operatorname{Ann}(y)$。然而任何自同态 $u$ 满足 $u(x)=2u((1,0))$，其第二坐标必为零，故不能等于 $y$。

零化子包含关系保证的是存在从循环子伪模 $Ax$ 到 $Ay$ 的同态，且它把 $x$ 送到 $y$。定义 $v(ax)=ay$。若 $ax=bx$，则 $a-b$ 消去 $x$，所以也消去 $y$，故映射良定义。它显然保持加法及左 $A$ 作用，并且满射。

为证明 $v(x)=y$，若 $x\ne0$，取 $a$ 使 $ax=x$。对任意 $b\in A$ 有 $(ba-b)x=0$，故 $(ba-b)y=0$。因此 $A(ay-y)=0$。若 $ay-y\ne0$，假设却要求 $ay-y\in A(ay-y)$，矛盾。故 $ay=y$，于是 $v(x)=y$。若 $x=0$，则 $Ay=0$，同一假设迫使 $y=0$。当 $Ax=M$ 时，上述同态即为题求的自同态。原假设并不保证它可延拓到整个 $M$。

---
