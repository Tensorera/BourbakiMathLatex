## 题面

**第 15 题** ¶

设 A 是环。证明每个平坦且有限表示的左 A-模 E 都是投射的。（给定左 A-模的满同态 $u: \mathbf{F} \to \mathbf{F}'$ ，设 $u'$ 是同态

$$
\operatorname{Hom} \left(1 _ {\mathbf {E}}, u\right): \operatorname{Hom} _ {\mathbf {A}} (\mathrm{E}, \mathrm{F}) \rightarrow \operatorname{Hom} _ {\mathbf {A}} (\mathrm{E}, \mathrm{F} ^ {\prime \prime})
$$

且设 $\bar{u}$ 是同态

$$
\operatorname{Hom} \left(u ^ {\prime}, 1 _ {G}\right): \operatorname{Hom} _ {\mathbf {Z}} \left(\operatorname{Hom} _ {A} (E, F ^ {\prime \prime}), G\right)\rightarrow \operatorname{Hom} _ {\mathbf {Z}} \left(\operatorname{Hom} _ {A} (E, F), G\right),
$$

其中 G 是可除 Z-模。先利用习题 14 证明 $\bar{u}$ 是单射；然后取适当的 G（《代数学》第二章 §2 习题 14），证明 $u'$ 是满射。）

## 解答

取内射余生成子 $D=\mathbb Q/\mathbb Z$。对任意满射 $u:F\to F'$，其对偶 $\operatorname{Hom}_{\mathbb Z}(F',D)\to\operatorname{Hom}_{\mathbb Z}(F,D)$ 单射。与左平坦模 $E$ 张量仍单射；由第 14 题的自然同构，这正是 $u'=\operatorname{Hom}_A(E,u)$ 的 $D$-对偶。若 $u'$ 非满射，其非零余核有到 $D$ 的非零映射：先在一个非零循环子群上构造，继而由内射性延拓。与商映射复合即给出对偶的非零核元，矛盾。所以 $\operatorname{Hom}_A(E,-)$ 保持满射，$E$ 投射。

---
