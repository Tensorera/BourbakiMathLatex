## 题面

让 $G$ 设图G满足：证明以下三个命题等价：

(a) $\mathbf{G}$ 是一个函数图。

(b) 如果 $\mathbf{X},\mathbf{Y}$ 是任意两个集合，则

$$
\overline {{{\mathbf {G}}}} (\mathbf {X} \cap \mathbf {Y}) = \overline {{{\mathbf {G}}}} (\mathbf {X}) \cap \overline {{{\mathbf {G}}}} (\mathbf {Y}).
$$

(c) 关系 $\mathbf{X} \cap \mathbf{Y} = \varnothing$ 蕴含

$$
\overline {{\mathbf {G}}} ^ {\mathbf {1}} (\mathbf {X}) \cap \overline {{\mathbf {G}}} ^ {\mathbf {1}} (\mathbf {Y}) = \varnothing .
$$

## 解答

把题面的上横线读作逆图 $G^{-1}$。若 $G$ 是函数图，一个 $x$ 若同时属于 $G^{-1}\langle X\rangle$ 和 $G^{-1}\langle Y\rangle$，由单值性，它在 $G$ 中的同一个对应值同时属于 $X$ 和 $Y$，故属于 $G^{-1}\langle X\cap Y\rangle$。反包含总成立，得到 (b)；令 $X\cap Y=\varnothing$ 即得 (c)。反过来，若有 $(x,y),(x,z)\in G$ 且 $y\ne z$，那么 $x$ 同时属于不交单点集 $\{y\}$ 和 $\{z\}$ 的逆像，违反 (c)。故 (c) 蕴含 (a)。

---
