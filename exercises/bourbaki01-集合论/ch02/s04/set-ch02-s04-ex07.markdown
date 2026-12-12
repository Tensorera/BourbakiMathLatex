## 题面

设 G、H、K 为三个图。证明关系

$$
(\mathbf {H} \circ \mathbf {G}) \cap \mathbf {K} \subset (\mathbf {H} \cap (\mathbf {K} \circ \overline {{\mathbf {G}}})) \circ (\mathbf {G} \cap (\overline {{\mathbf {H}}} \circ \mathbf {K})).
$$

## 解答

若 $(x,z)\in(H\circ G)\cap K$，取 $y$ 使 $(x,y)\in G$、$(y,z)\in H$。又有 $(x,z)\in K$，所以 $y\xrightarrow{G^{-1}}x\xrightarrow K z$ 证明 $(y,z)\in K\circ G^{-1}$，而 $x\xrightarrow K z\xrightarrow{H^{-1}}y$ 证明 $(x,y)\in H^{-1}\circ K$。因此同一个 $y$ 同时见证两项交集的复合，得所求包含。

---
