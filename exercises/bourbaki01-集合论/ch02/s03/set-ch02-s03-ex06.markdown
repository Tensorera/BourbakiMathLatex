## 题面

对每个图 G，设 $G'$ 为图 $((\mathrm{pr}_{1}\mathrm{G}) \times (\mathrm{pr}_{2}\mathrm{G})) - \mathrm{G}$ . 证明

$$
(\overline {{\mathbf {G}}}) ^ {\prime} = \overline {{\widehat {\mathbf {G}}}} ^ {\prime},
$$

以及

$$
\mathbf {G} \circ (\overline {{\mathbf {G}}}) ^ {\prime} \subset \Delta_ {\mathbf {B}} ^ {\prime}, \quad (\overline {{\mathbf {G}}}) ^ {\prime} \circ \mathbf {G} \subset \Delta_ {\mathbf {A}} ^ {\prime}
$$

如果 $\mathbf{A} \supset \mathrm{pr}_1\mathbf{G}$ 并且 $\mathbf{B} \supset \mathrm{pr}_2\mathbf{G}$ . 证明

$$
\mathbf {G} = \left(\operatorname{pr} _ {1} \mathbf {G}\right) \times \left(\operatorname{pr} _ {2} \mathbf {G}\right)
$$

当且仅当

$$
\mathbf {G} \circ \overline {{\mathbf {G}}} ^ {\prime} \circ \mathbf {G} = \varnothing .
$$

## 解答

写 $U=\operatorname{pr}_1G$、$V=\operatorname{pr}_2G$，并记 $G'=(U\times V)\setminus G$。英文原版的逆图公式为 $(G^{-1})'=(G')^{-1}$，因为交换坐标将 $U\times V$ 与 $V\times U$ 互换，同时保持补集关系。

若 $(y,z)\in G\circ(G^{-1})'$，有 $x$ 使得 $(x,y)\notin G$ 但 $(x,z)\in G$，且 $y,z\in V$，故 $y\ne z$。于是该复合包含于 $\Delta_B'=(B\times B)\setminus\Delta_B$。若 $(x,z)\in(G^{-1})'\circ G$，有 $y$ 使得 $(x,y)\in G$ 而 $(z,y)\notin G$，且 $x,z\in U$，故 $x\ne z$，得到另一个包含。

若 $G=U\times V$，则 $G'$ 为空，自然 $G\circ(G')^{-1}\circ G=\varnothing$。反过来，若 $(x,y)\in G'$，取 $x_0,y_0$ 使 $(x_0,y),(x,y_0)\in G$（因 $x\in U,y\in V$）。路径 $x_0\xrightarrow{G}y\xrightarrow{(G')^{-1}}x\xrightarrow{G}y_0$ 给出该复合的元素。这证明逆命题。

---
