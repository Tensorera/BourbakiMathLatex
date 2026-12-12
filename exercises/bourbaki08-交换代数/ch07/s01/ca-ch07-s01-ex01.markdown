## 题面

**第 1 题**

设 K 是域，A 是形式幂级数环 K[[T]] 中由 T 的系数为 0 的那些级数组成的子环；A 是一个 Noether 局部整环，但不是整闭的。

**(a)** 证明 A 的每个非零且异于 A 的主理想都含有唯一的形如 $T^{n} + \lambda T^{n+1}$ 的元素，其中 $\lambda \in K$ ，$n \geqslant 2$ ；此外，这个理想含有所有的幂 $T^{m}$ ，其中 $m \geqslant n + 2$ 。由此推出，A 的非主理想恰是诸理想 $AT^{n} + AT^{n+1}$ ，其中 $n \geqslant 2$ 。

**(b)** 证明 A 的每个分式理想都是除性的（证明每个非主理想是两个主理想之交）。描述幺半群 D(A) 的结构。A 的素理想只有极大理想 $m = AT^{2} + AT^{3}$ 与 (0)。

## 解答

令 $V=K[[T]]$，则 $A=K+T^2V$，分式域为 $K((T))$（因为 $T=T^3/T^2$）。$A=K[[T^2]]+T^3K[[T^2]]$，故它是 Noether 的。常数项非零的元素在 $A$ 中可逆，因此它局部，而 $T$ 整于 $A$ 却不在其中。

**(a)** 若 $f\in A$ 非零且非单位，令 $n=\operatorname{ord}_T(f)\ge2$。因为 $f/T^n$ 在 $V$ 中可逆，有 $fT^2V=T^{n+2}V$。归一化 $f$ 的首项并减去后面的 $T^{n+2}V$，便有唯一的最低阶归一元 $T^n+\lambda T^{n+1}$，其中 $\lambda\in K$，且
$$
Af=K(T^n+\lambda T^{n+1})+T^{n+2}V .
$$
这里唯一性指取此理想的最低阶 $n$，因为理想还包含更高阶的许多纯幂。若 $I$ 是任意非零真理想，取它的最小阶 $n$，它就包含 $T^{n+2}V$。它在 $T^nV/T^{n+2}V$ 中的像若一维，则为上述主理想；若二维，则 $I=T^nV=AT^n+AT^{n+1}$。后者确非主，故得列表。

**(b)** 对每个整数 $n$，
$$
T^nV=AT^{n-2}\cap A(T^{n-2}+T^{n-1}),
$$
因为右边两个主分式理想模 $T^nV$ 对应不同的一维直线。因此任何非主理想（先乘以分母归入 $A$）也是主分式理想之交，即为除性的。写
$P(n,\lambda)=AT^n(1+\lambda T)$、$N(n)=T^nV$，所有非零分式理想恰是这两类，$n\in\mathbb Z,\lambda\in K$。除子相加由理想相乘给出：
$$
P(n,\lambda)P(m,\mu)=P(n+m,\lambda+\mu),\quad
P(n,\lambda)N(m)=N(n+m),\quad N(n)N(m)=N(n+m).
$$
单位为 $P(0,0)$。序为反包含：$P(n,\lambda)\subseteq P(m,\mu)$ 当且仅当 $n\ge m+2$ 或 $(n,\lambda)=(m,\mu)$；$N(n)\subseteq P(m,\mu)$ 当且仅当 $n\ge m+2$；而 $N(n)\subseteq N(m)$ 及 $P(n,\lambda)\subseteq N(m)$ 都等价于 $n\ge m$。这些直接由 (a) 的截断给出。最后 $V=A+AT$ 有限整于 $A$，其谱只有零理想及极大理想，按上升定理收缩覆盖 $\operatorname{Spec}A$。故 $A$ 的谱恰为 $(0)$ 和 $T^2V=AT^2+AT^3$。

---
