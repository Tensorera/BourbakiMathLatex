## 题面

¶ 设 $\top$ 与 $\bot$ 是 E 上的两个内律，各有一个单位元；若由每个律导出的 E 在自身上的左作用关于另一个律是分配的，则 E 的每个元素在这两个律下都是幂等的（若 $e$ 是 $\top$ 的单位元， $u$ 是 $\bot$ 的单位元，先证明 $e \perp e = e$ ，注意 $e = e \perp (u \top e)$ ）。

## 解答

设 $e$ 是 $\top$ 的单位元，$u$ 是 $\perp$ 的单位元。按题设，固定任一左因子后，每个律对另一律都满足分配律。于是
$$
e=e\perp(u\top e)
 =(e\perp u)\top(e\perp e)
 =e\top(e\perp e)=e\perp e.
$$
对任意 $x\in E$，由 $x\top(e\perp e)=(x\top e)\perp(x\top e)$ 得 $x=x\perp x$。再用同样的两个分配律交换两个运算的角色，即
$$
u=u\top(e\perp u)
 =(u\top e)\perp(u\top u)=u\top u,\qquad
x=x\perp(u\top u)=(x\perp u)\top(x\perp u)=x\top x.
$$
故每个元素在两个律下都幂等。

---
