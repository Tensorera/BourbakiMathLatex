## 题面

设 G, H 是两个图。证明关系 $pr_{1}H \subset pr_{1}G$ 等价于 $H \subset H \circ G \circ G$ 。由此推出 $G \subset G \circ G \circ G$ .

## 解答

英文原版中间有逆图符号，等式应读为
$$
\operatorname{pr}_1H\subset\operatorname{pr}_1G
\quad\Longleftrightarrow\quad H\subset H\circ G^{-1}\circ G.
$$
若 $(x,z)\in H$ 且 $x\in\operatorname{pr}_1G$，取 $y$ 使 $(x,y)\in G$，便有路径 $x\xrightarrow{G}y\xrightarrow{G^{-1}}x\xrightarrow{H}z$。反过来，若每个 $H$ 对均在此复合中，则路径的首步属于 $G$，故每个第一坐标都在 $\operatorname{pr}_1G$。取 $H=G$，得 $G\subset G\circ G^{-1}\circ G$。如果按题面省去逆号，取 $G=H=\{(0,1)\}$，右边的三重复合为空，足见该字面说法不成立。

---
