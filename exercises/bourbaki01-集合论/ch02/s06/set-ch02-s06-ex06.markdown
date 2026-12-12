## 题面

设 G, H 是 E 上两个等价的图。则 $G \circ H$ 是 E 上等价的图当且仅当 $G \circ H = H \circ G$ 。图 $G \circ H$ 此时是 E 上包含 G 和 H 的所有等价图的交集。

## 解答

$(G\circ H)^{-1}=H\circ G$，所以若 $G\circ H$ 等价则它对称，必有 $G\circ H=H\circ G$。反过来，若两者相等，复合含 $\Delta_E$、对称，而且
$$
(G\circ H)^2=G^2\circ H^2=G\circ H,
$$
所以也传递。因 $G,H$ 自反，$G\circ H$ 含二者；任意同时包含二者的等价图由传递性必包含其复合。故该复合就是这些等价图的交。

---
