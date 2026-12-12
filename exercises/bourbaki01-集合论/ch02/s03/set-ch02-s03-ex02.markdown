## 题面

设 $G$ 为一个图。证明关系 $X \subset \mathrm{pr}_1 G$ 等价于 $X \subset \overline{G} \langle G \langle X \rangle \rangle$ .

## 解答

写 $G^{-1}$ 表示逆图。若 $x\in X\subset\operatorname{pr}_1G$，取 $y$ 使 $(x,y)\in G$，于是 $y\in G\langle X\rangle$ 且 $x\in G^{-1}\langle G\langle X\rangle\rangle$。反过来，任何属于后一集合的 $x$ 都与某个 $y$ 构成 $G$ 的元素，因此 $x\in\operatorname{pr}_1G$。结合对 $X$ 的包含，即得等价。

---
