## 题面

设 $\top$ 与 $\bot$ 是集合 $E$ 上的两个内律，使得 $\bot$ 关于 $\top$ 是右分配的。

(a) 若律 $\top$ 有单位元 $e$ ，则 $x \perp e$ 在律 $\top$ 下是幂等的，对所有 $x \in \mathbb{E}$ ；若进一步存在 $y$ 使得 $x \perp y$ 在律 $\top$ 下可消去，则 $x \perp e = e$ 。

(b) 若律 $\perp$ 有单位元 u，且存在 $z \in E$ 对律 $\perp$ 与 $\top$ 都可消去，则 u 在律 $\top$ 下可消去。

## 解答

**(a)** 由右分配律，
$$
x\perp e=x\perp(e\top e)=(x\perp e)\top(x\perp e).
$$
若 $x\perp y$ 可消去，则
$$
(x\perp e)\top(x\perp y)
=x\perp(e\top y)=x\perp y=e\top(x\perp y).
$$
在右侧消去 $x\perp y$ 即得 $x\perp e=e$。

**(b)** 若 $u\top a=u\top b$，在两边左乘 $z$（用 $\perp$），由分配律得到
$$
z\top(z\perp a)=z\top(z\perp b),
$$
因为 $z\perp u=z$。先用 $\top$ 消去左侧的 $z$，再用 $\perp$ 消去左侧的 $z$，得到 $a=b$。若 $a\top u=b\top u$，相同的左乘给出 $(z\perp a)\top z=(z\perp b)\top z$。在 $\top$ 中从右侧消去 $z$ 后，再在 $\perp$ 中从左侧消去 $z$，同样得到 $a=b$。故 $u$ 在 $\top$ 下左右都可消去。

---
