## 题面

设 A、B 是环，P 是一个 (A, B)-双模，Q 是一个 (B, A)-双模。设 $\varphi: P \otimes_{B} Q \to A$ 是一个 (A, A)-双模同态，$\psi: Q \otimes_{A} P \to B$ 是一个 (B, B)-双模同态，满足对 P 中的 x, y 与 Q 中的 u, v 有 $\varphi(x \otimes u)y = x\psi(u \otimes y)$ 及 $u\varphi(x \otimes v) = \psi(u \otimes x)v$。设 $\varphi$ 是满射。

a) 证明 A-模 P 是生成模。

b) 证明 $\varphi$ 是同构。

c) 构造 Q 与 $\operatorname{Hom}_{\mathbb{B}}(\mathrm{P}, \mathrm{B})$ 之间的一个 (B, A)-双模同构。

## 解答

取有限族 $x_i\in P,u_i\in Q$ 使 $\sum_i\varphi(x_i\otimes u_i)=1$。

**a)** 映射 $x\mapsto\varphi(x\otimes u_i)$ 是左 $A$-线性的，且其迹值之和含 $1$。等价地，$P^t\to A$、$(y_i)\mapsto\sum_i\varphi(y_i\otimes u_i)$ 满射。故 $P$ 为生成模。

**b)** 定义 $\eta(a)=\sum_i a x_i\otimes u_i$。显然 $\varphi\eta=1_A$。利用两条相容关系，
$$
\eta\varphi(x\otimes u)
=\sum_i x\psi(u\otimes x_i)\otimes u_i
=x\otimes\sum_i u\varphi(x_i\otimes u_i)
=x\otimes u.
$$
故 $\varphi$ 是双模同构。

**c)** 定义 $u\mapsto f_u$，其中 $f_u(x)=\psi(u\otimes x)$。$f_u$ 为右 $B$-线性，此映射保持左 $B$-作用和右 $A$-作用（右作用在对偶上为预合成 $x\mapsto ax$）。相容式给出
$$
x=\sum_i x_i\psi(u_i\otimes x),\qquad
u=\sum_i\psi(u\otimes x_i)u_i.
$$
因而其逆为 $f\mapsto\sum_i f(x_i)u_i$，两个复合由这两式直接验证。

---
