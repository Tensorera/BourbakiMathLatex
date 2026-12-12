## 题面

让 $(\mathbf{G}_i)_{i\in \mathbf{I}}$ 为一族图，并设 $\mathbf{H}$ 为一个图。证明

$$
\left(\bigcup_ {i \in I} G _ {i}\right) \circ H = \bigcup_ {i \in I} (G _ {i} \circ H) \quad \text { 且 } \quad H \circ \left(\bigcup_ {i \in I} G _ {i}\right) = \bigcup_ {i \in I} (H \circ G _ {i}).
$$

## 解答

若 $(x,z)\in(\bigcup_i G_i)\circ H$，存在 $y$ 使 $(x,y)\in H$ 且 $(y,z)\in\bigcup_iG_i$。后一个条件等价于某个 $i$ 的 $G_i$ 含 $(y,z)$，故等价于 $(x,z)\in\bigcup_i(G_i\circ H)$。对 $H\circ(\bigcup_iG_i)$，同样将 $i$ 的存在条件放到复合外即可。

---
