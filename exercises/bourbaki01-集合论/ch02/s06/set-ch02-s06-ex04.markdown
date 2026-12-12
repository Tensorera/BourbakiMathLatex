## 题面

让 $G$ 是集合上一个等价关系的图 $E$ 证明：如果 $A$ 是一个图，使得 $A \subset G$ 并且 $\operatorname{pr}_1 A = E$ （分别） $\operatorname{pr}_2 A = E$ ），则

$$
\mathbf {G} \circ \mathbf {A} = \mathbf {G} (\text { 分别 } \quad \mathbf {A} \circ \mathbf {G} = \mathbf {G});
$$

此外，如果 B 是任意图，我们有 $(G \cap B) \circ A = G \cap (B \circ A)$ （分别） $A \circ (G \cap B) = G \cap (A \circ B)$ ).

## 解答

设 $\operatorname{pr}_1A=E$。由 $A\subset G$ 和传递性，$G\circ A\subset G$。反过来，对 $(x,z)\in G$，可取 $y$ 使 $(x,y)\in A$。由 $xGy$、$xGz$ 得 $yGz$，故 $(x,z)\in G\circ A$。再若 $(x,z)\in G\cap(B\circ A)$，取 $y$ 使 $(x,y)\in A$、$(y,z)\in B$。同理，$xGy$ 及 $xGz$ 给出 $yGz$，所以 $(y,z)\in G\cap B$，得到 $(x,z)\in(G\cap B)\circ A$。反包含使用复合的单调性及 $G\circ A=G$。若 $\operatorname{pr}_2A=E$，把上面两式应用于 $A^{-1},B^{-1}$ 并取逆图，即得到另两式。

---
