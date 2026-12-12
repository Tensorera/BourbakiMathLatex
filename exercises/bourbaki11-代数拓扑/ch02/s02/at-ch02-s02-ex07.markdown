## 题面

设 G 是一个右作用于集合 X 上的群，A 是 G 的一个子集。Schreier 图 $\mathcal{G}_{\mathrm{G}}(\mathrm{X},\mathrm{A})$ 是由以下方式定义的箭图 $(\mathrm{S},\mathrm{F},o,t)$：

- 其顶点集为 S = X；

- 其箭集为 F = X × A；

- 映射 $o$ 与 $t$ 由 $o(x, a) = x$ 与 $t(x, a) = x \cdot a$（对一切 $(x, a) \in \mathrm{X} \times \mathrm{A}$）给出。

当 X = G 且 G 通过右乘作用于其上时，我们把这个箭图记作 $\mathcal{G}(G,A)$，并称之为 G 相对于 A 的 Cayley 箭图。

我们把与这个箭图相伴的图称为 Schreier 图（相应地，Cayley 图）。

**a)** 证明箭图 $\mathcal{G}_{\mathrm{G}}(\mathrm{X},\mathrm{A})$ 连通当且仅当由 A 生成的 G 的子群 H 在 X 上至多有一个轨道。

**b)** 设 A 生成 G。证明 Cayley 图 $\mathcal{G}(\mathrm{G},\mathrm{A})$ 连通，且它是二部的当且仅当存在群同态 $\varphi \colon \mathrm{G}\to \mathbf{Z} / 2\mathbf{Z}$ 使得 $\varphi (a) = 1$（对所有 $a\in \mathrm{A}$）。

**c)** 证明存在 G 在 Cayley 图 $\mathcal{G}(\mathrm{G},\mathrm{A})$ 上的唯一作用，使得 G 在该图顶点上诱导的作用是 G 通过左乘作用于其自身的作用。

## 解答

**a)** 图中忽略方向走一步，就是右乘某个 $a\in A$ 或 $a^{-1}$。有限步能到达的点恰是子群 $H=\langle A\rangle$ 的轨道，因此连通分支即轨道，涵盖空顶点集。

**b)** 生成性给连通。若有题述同态，给顶点 $x$ 标 $\varphi(x)$，每条边都变色。反之，使单位元取色 $0$。每个 $a^{\pm1}$ 翻转颜色，所以 $g$ 的颜色是任一以生成元表示的词的奇偶数。将表示相接知颜色对乘法可加，得到所求同态。

**c)** 存在性由 $g(x,a)=(gx,a)$，并将反箭一同送至反箭。在原 Cayley 箭图上，同一有序端点最多一条箭（其标记唯一为 $x^{-1}y$），故作用唯一；要求保持原箭子集的伴随图作用也唯一。若伴随图仅视为不带原箭标记的普通图，唯一性一般不成立：取 $G=C_2$、$A=\{a\}$ 为非单位元，原箭图有两条反向箭，形式加反箭得两条平行无向边。左乘生成元可交换两边，也可固定每条无向边而倒转其方向；两者都给该群作用且在顶点相同。

---
