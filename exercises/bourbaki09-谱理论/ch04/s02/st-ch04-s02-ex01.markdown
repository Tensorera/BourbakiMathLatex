## 题面

除另有说明外，在本节的各习题中，E 表示一个复希尔伯特空间。

设 $u$ 是 E 的自同态，其像在 E 中是闭的。设 $q$ 是 E 的正交投影算子，并设 $v$ 是 E 的像的自同态 $x \mapsto q(u(x))$ 。

**a)** $v$ 的伴随是 E 的像的自同态 $x \mapsto q(u^{*}(x))$ 。

**b)** 若 $u$ 是埃尔米特的，则 $v$ 是埃尔米特的。

**c)** 有可能 $u$ 是正规的而 $v$ 不是正规的。

## 解答

设 $F=qE$，压缩指 $v=q u|_F$。题面中「E 的像」在此应读为 $q$ 的像。对 $x,y\in F$，有 $\langle x,vy\rangle=\langle x,uy\rangle=\langle u^*x,y\rangle=\langle qu^*x,y\rangle$，故 a) 成立，b) 随即成立。c) 取 $\mathbb C^3$ 上的三循环酉算子 $ue_j=e_{j+1\bmod3}$，压缩到前两个坐标得到二维单边移位，其 $vv^*$ 与 $v^*v$ 是不同的一维投影。

---
