## 题面

一个图 $\mathbf{G}$ 是集合 $\mathbf{E}$ 上等价关系的图，当且仅当 $\mathrm{pr}_1\mathbf{G} = \mathbf{E}$ , $\mathbf{G} \circ \overline{\mathbf{G}} \circ \mathbf{G} = \mathbf{G}$ ，以及 $\Delta_{\mathbf{E}} \subset \mathbf{G}$ ( $\Delta_{\mathbf{E}}$ 为 $\mathbf{E}$ 的对角线).

## 解答

对任一 $E$ 上的等价图 $G$，第一投影为 $E$、含对角线、$G^{-1}=G$ 且 $G\circ G=G$，所以三个条件必要。

逆向还需要题目在上下文中常约定的 $G\subset E\times E$，或另加 $\operatorname{pr}_2G\subset E$。按任意图的字面，取 $E=\{0\}$、$G=\{(0,0),(0,1)\}$，则三个条件全成立（$G$ 是直积图），但它的第二个元素不在 $E$，故不是 $E$ 上等价关系的图。

若加入 $G\subset E\times E$，由 $\Delta_E\subset G$ 得自反。对 $(x,y)\in G$，路径 $y\to y\to x\to x$ 的三步分别属于 $G,G^{-1},G$，故 $(y,x)\in G$，得对称。若 $(x,y),(y,z)\in G$，用路径 $x\to y\to y\to z$，其三步同样分别属于这三个图，故 $(x,z)\in G$，得传递性。

---
