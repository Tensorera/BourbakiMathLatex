## 题面

**第 7 题** ¶

设 A 是一个环（可以没有单位元），满足在 A 中 $2a = 0$ 蕴含 $a = 0$。令 U 是 A 的子环，也是由 A 关联的李 Z-代数的理想。

**(a)** 若 $x, y$ 属于 U，则 $(xy - yx)\mathrm{A} \subset \mathrm{U}$（写成：

$$
(x y - y x) s = x (y s) - (y s) x - y (x s - s x))
$$

并且 $\mathrm{A}(xy - yx)\mathrm{A} \subset \mathrm{U}$（写成：

$$
r (x y - y x) s = (x y - y x) s r + r [ (x y - y x) s ] - [ (x y - y x) s ] r).
$$

**(b)** 假设 U 是交换的。设 $x \in \mathbf{U}$，$s \in \mathbf{A}$，且 $y = xs - sx$。证明 $(yt)^3 = 0$ 对所有 $t \in \mathbf{A}$ 都成立。（元素 $x$ 与 $xs - sx$ 及 $xs^2 - s^2x$ 交换；由此推出 $2(xs - sx)^2 = 0$，从而 $y^2 = 0$。同理，$(yt - ty)^2 = 0$ 对所有 $t \in \mathbf{A}$ 成立。）

**(c)** 此后假设 A 的双边理想只有 $\{0\}$ 和 A，并且对 A 的每个非零元素 y，都存在 $t \in A$ 使 yt 不是幂零的。证明：若 $U \neq A$，则 U 包含于 A 的中心。（利用 $\langle a\rangle$ 证明 U 交换，再利用 $\langle b\rangle$。）

**(d)** 设 V 是与 A 关联的李 Z-代数的理想。则 V 包含于 A 的中心，或 $V \supset [A, A]$。（对 $t \in A$，使用满足 $[t, A] \subset V$ 的 t 的集合 U 应用（c）；使用恒等式 $[xy, z] = [x, yz] + [y, zx]$。）

## 解答

---
