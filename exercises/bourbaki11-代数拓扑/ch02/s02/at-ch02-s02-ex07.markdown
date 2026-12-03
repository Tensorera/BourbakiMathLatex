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

---
