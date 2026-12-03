## 题面

证明：在第 2 号的条件之下，若假设 E 是有限生成的左 A-模，且 F 是投射右 B-模，则典范同态（7）（第 2 号）是双射。

## 解答

第 2 号中的（7）为
$$
\operatorname{Hom}_A(E,G)\otimes_B F\to
\operatorname{Hom}_A(E,G\otimes_B F),\qquad
u\otimes y\mapsto(x\mapsto u(x)\otimes y).
$$
这里 $F$ 须是左 $B$-模，与正文一致。若 $F=B^{(J)}$，两端分别识别为 $\operatorname{Hom}_A(E,G)^{(J)}$ 和 $\operatorname{Hom}_A(E,G^{(J)})$。由于 $E$ 有限生成，任一到 $G^{(J)}$ 的同态的像仅占用生成元的像所占的有限多个坐标。因此中间自然映射为同构。一般投射 $F$ 是某个自由模的直因子，而这两个函子都保持有限直和。利用（7）对包含和投影的自然性，可知它在这个直因子上仍为同构。

---
