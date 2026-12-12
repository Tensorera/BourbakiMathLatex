## 题面

设 A、B 是两个集合，并设 G 是一个图。证明

$$
(\mathbf {A} \times \mathbf {B}) \circ \mathbf {G} = \overline {{\mathbf {G}}} ^ {- 1} \langle \mathbf {A} \rangle \times \mathbf {B} \quad \text { 且 } \quad \mathbf {G} \circ (\mathbf {A} \times \mathbf {B}) = \mathbf {A} \times \mathbf {G} \langle \mathbf {B} \rangle .
$$

## 解答

第一个右侧按英文原版为 $G^{-1}\langle A\rangle\times B$，其中 $G^{-1}$ 是逆图。事实上 $(x,z)\in(A\times B)\circ G$ 当且仅当 $z\in B$ 且有 $y\in A$ 使 $(x,y)\in G$，这就是该直积。类似地 $(x,z)\in G\circ(A\times B)$ 当且仅当 $x\in A$ 且有 $y\in B$ 使 $(y,z)\in G$，等价于 $(x,z)\in A\times G\langle B\rangle$。

---
