## 题面

设 E 为右 A-模，F 为自由左 A-模。证明：若 x 是 E 的自由元素，y 是 F 中一个 $\neq0$ 的元素，则 $x\otimes y\neq0$ ；若 A 还是交换的且 y 是 F 的自由元素，则 $x\otimes y$ 在 A-模 $E\otimes_{A}F$ 中是自由的。

## 解答

选 $F$ 的一组左基 $(e_j)$，写 $y=\sum_j a_j e_j$。典范同构 $E\otimes_A F\simeq E^{(J)}$ 将 $x\otimes y$ 变成 $(xa_j)_j$。若 $y\ne0$，某个 $a_j\ne0$，而 $x$ 自由使 $xa_j\ne0$。

若 $A$ 交换且 $a(x\otimes y)=0$，则每个 $x(aa_j)=0$，故每个 $aa_j=0$。于是 $ay=0$，再由 $y$ 自由得 $a=0$，即 $x\otimes y$ 自由。

---
