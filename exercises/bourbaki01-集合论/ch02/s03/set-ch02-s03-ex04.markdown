## 题面

若 G 是一个图，证明 $\phi \circ G = G \circ \phi = \phi$ ，以及 $\overline{G} \circ G = \phi$ 当且仅当 $G = \phi$ .

## 解答

含有空图的复合没有任何中间见证，所以 $\varnothing\circ G=G\circ\varnothing=\varnothing$。若 $(x,y)\in G$，则 $(x,x)\in G^{-1}\circ G$，以 $y$ 为中间点。因此这个复合为空便迫使 $G$ 为空，反向由第一式得出。

---
