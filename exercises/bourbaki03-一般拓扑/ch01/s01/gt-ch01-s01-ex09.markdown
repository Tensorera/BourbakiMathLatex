## 题面

设 X 是一个集合，$M \to \overline{M}$ 是 $\mathfrak{P}(X)$ 到其自身上的一个映射，使得：1) $\overline{\varnothing} = \varnothing$；2) 对每个 $M \subset X$ 有 $M \subset \overline{M}$；3) 对每个 $M \subset X$ 有 $\overline{M} = \overline{M}$；4) 对所有 $M \subset X$ 与 $N \subset X$ 有

$$
\overline {{\mathbf {M} \cup \mathbf {N}}} = \overline {{\mathbf {M}}} \cup \overline {{\mathbf {N}}}.
$$

证明 X 上存在唯一的拓扑，使得 $\overline{M}$（对所有 $M \subset X$）是 M 关于这个拓扑的闭包（借助其闭集来定义这个拓扑）。

## 解答

记该算子为 $C$。有限并公式给单调性：$M\subset N$ 时 $C(N)=C(M\cup N)=C(M)\cup C(N)$。定点族含 $\varnothing,X$ 并对有限并封闭。若每个 $F_i$ 都是定点，$C(\bigcap_i F_i)\subset\bigcap_i C(F_i)=\bigcap_i F_i$，反包含由扩张性给出。由此定点族可作闭集族。由幂等性 $C(M)$ 为闭集，由扩张性包含 $M$，由单调性又包含于所有含 $M$ 的闭集，故为闭包。任何实现该算子的拓扑都有这一闭集族，于是唯一。原印本若把映射说成满射，这不是必要条件；幂等的满射必为恒等。

---
