## 题面

**第 27 题**

第 4 节的约定除非另有说明均有效。

令 A 为带单位元 1 的结合代数，并令$\mathrm{A}_0 = \mathrm{A} \supset \mathrm{A}_1 \supset \dots \supset \mathrm{A}_n \supset \dots$为 A 的双边理想递减序列，满足$\mathrm{A}_i \cdot \mathrm{A}_j \subset \mathrm{A}_{i+j}$。令 G 为单位元$e$的群，并令$f: \mathrm{G} \to \mathrm{A}$为映射，满足$f(e) = 1$、$f(xy) = f(x) \cdot f(y)$，且$1 - f(x) \in \mathrm{A}_1$对所有$x \in \mathrm{G}$成立。令$\mathrm{H}_n$表示所有$x \in \mathrm{G}$中满足$1 - f(x) \in \mathrm{A}_n$者的集合。证明$\mathrm{H}_n$满足习题 26 的条件。证明映射$x \mapsto f(x) - 1$在取商后定义了李代数$\mathrm{gr}(\mathrm{G})$到与分次环$\mathrm{gr}(\mathrm{A}) = \sum \mathrm{A}_n / \mathrm{A}_{n+1}$相关的李代数中的单射同态（参见《交换代数》第三章）。

## 解答

写 $X=f(x),Y=f(y)$，它们是单位。令 $u=X-1,\ v=Y-1$。由于 $XY-1=u+v+uv$ 且 $X^{-1}-1=-X^{-1}u$，各 $H_i$ 是子群，递减且 $H_1=G$。若 $u\in A_i,\ v\in A_j$，则
$$
f((x,y))-1=(XY-YX)X^{-1}Y^{-1}
                =(uv-vu)X^{-1}Y^{-1}\in A_{i+j}.
$$
故满足第 26 题的假设。

对 $x,y\in H_i$，上面的乘积公式模 $A_{i+1}$ 给出 $f(xy)-1\equiv u+v$，因 $A_{2i}\subseteq A_{i+1}$。由定义该映射的核恰为 $H_{i+1}$，所以在每个分次层上诱导单射。由于 $X^{-1}Y^{-1}\equiv1\pmod{A_1}$，交换子公式模 $A_{i+j+1}$ 变成 $uv-vu$。这说明各分次单射组成与关联分次环交换子括号相容的李代数单射。

---
