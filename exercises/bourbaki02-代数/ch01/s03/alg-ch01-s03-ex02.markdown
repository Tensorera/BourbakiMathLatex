## 题面

设 $\bot$ 是 E 上的一个关于结合的内律 $\top$ 双重分配的内律；证明，若 $x \perp x'$ 与 $y \perp y'$ 在律 $\top$ 下是可消去的，则 $x \perp y'$ 与 $y \perp x'$ 在律 $\top$ 下可交换（以两种不同的方式计算复合 $(x \top y) \perp (x' \top y')$ ）。特别地，若律 $\bot$ 有单位元，则律 $\top$ 下两个可消去的元素在该律下可交换；若 E 的所有元素在律 $\top$ 下都可消去，则该律是交换的。

## 解答

记 $A=x\perp x'$、$B=x\perp y'$、$C=y\perp x'$、$D=y\perp y'$。对 $(x\top y)\perp(x'\top y')$ 先在第一变元上分配，再在第二变元上分配，得到
$$
(A\top B)\top(C\top D).
$$
以相反次序分配则得到 $(A\top C)\top(B\top D)$。利用 $\top$ 的结合律，把两式写成 $A\top((B\top C)\top D)$ 与 $A\top((C\top B)\top D)$。先从左侧消去 $A$，再从右侧消去 $D$，得 $B\top C=C\top B$。

若 $u$ 是 $\perp$ 的单位元，取 $x=y=u$，令 $x'=a,y'=b$ 为任意两个在 $\top$ 下可消去的元素。此时 $(A,B,C,D)=(a,b,a,b)$，上式说明 $a$ 和 $b$ 可交换。若每个元素都可消去，就得到整个律 $\top$ 的交换性。

---
