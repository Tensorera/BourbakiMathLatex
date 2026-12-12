## 题面

图 G 是函数式的，当且仅当对于每个集合 X，我们有

$$
\mathbf {G} \langle \overline {{\mathbf {G}}} ^ {- 1} \langle \mathbf {X} \rangle \rangle \subset \mathbf {X}.
$$

## 解答

依英文原版，内层的逆图只取一次，即条件为 $G\langle G^{-1}\langle X\rangle\rangle\subset X$。若 $G$ 单值，$y\in G\langle G^{-1}\langle X\rangle\rangle$ 意味着某个 $x$ 同时经 $G$ 对应 $y$ 和某个 $z\in X$，故 $y=z\in X$。反过来，若 $(x,y),(x,z)\in G$，取 $X=\{y\}$，便有 $z\in G\langle G^{-1}\langle X\rangle\rangle\subset\{y\}$，故 $z=y$。

---
