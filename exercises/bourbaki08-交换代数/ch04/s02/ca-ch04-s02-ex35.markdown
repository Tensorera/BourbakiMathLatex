## 题面

**第 35 题** \*

设 K 是交换域，B 是以 R 为阶群的赋值环，由“形式幂级数” $\sum_{x} c_{x} T^{x}$ 组成，其中 $c_{x} \in \mathbf{K}$ ，$x \in \mathbf{R}_{+}$ ，且诸 $x$ 中使 $c_{x} \neq 0$ 者组成的集是良序的；§1 习题 2 中定义的环 A 是 B 的子环，且 B 是平坦 A-模。若 C 是 §1 习题 2 中定义的 A-模，证明 $\operatorname{Ass}_{\mathbf{B}}(\mathbf{C} \otimes_{\mathbf{A}} \mathbf{B}) \neq \varnothing$ ，尽管 $\operatorname{Ass}_{\mathbf{A}}(\mathbf{C}) = \varnothing$ （考虑 C $\otimes_{\mathbf{A}} \mathbf{B} = \mathbf{B}/\mathfrak{a}\mathbf{B}$ 中由 B 的一个赋值为 $\alpha$ 的元素的典范像所得到的元素）。*

## 解答

$B$ 在 $A$ 上无挠，而赋值整环的每个有限生成理想为主理想；与每个这样的非零主理想包含张量就是乘一个非零元，仍单射，故 $B$ 平坦。扩张理想 $\mathfrak aB$ 恰由赋值 $>\alpha$ 的元组成。一个方向由积与和的赋值规则；反之若 $v(b)>\alpha$，取有理数 $\alpha<r<v(b)$，则 $T^r\in\mathfrak a$ 且 $b/T^r\in B$。

在 $C\otimes_A B=B/\mathfrak aB$ 中，$T^\alpha$ 的类非零，其零化子恰为所有正赋值元的理想，因为 $v(T^\alpha b)>\alpha$ 等价于 $v(b)>0$。这是 $B$ 的极大理想，所以给出一个伴随素理想。$C$ 在 $A$ 上的伴随素集合为空，已在 §1 第 2 题证明。

---
