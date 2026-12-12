## 题面

如果 $\mathbf{G}$ 是一个图，使得

$$
\mathbf {G} \circ \overline {{{{\mathbf {G}}}}} ^ {- 1} \circ \mathbf {G} = \mathbf {G},
$$

证明 $\overline{\mathbf{G}}\circ \mathbf{G}$ 并且 $\mathbf{G}\circ \overline{\mathbf{G}}$ 分别是 $\mathfrak{pr}_1\mathbf{G}$ 并且 $\mathfrak{pr}_2\mathbf{G}$ 上的等价关系的图。

## 解答

这里题首条件的中间是逆图，只取一次，即英文原版的 $G\circ G^{-1}\circ G=G$。记 $D=G^{-1}\circ G$、$C=G\circ G^{-1}$。$D$ 的两坐标都在 $\operatorname{pr}_1G$，且以任一 $(x,y)\in G$ 为见证有 $(x,x)\in D$；交换路径两端得 $D=D^{-1}$。由结合律及假设，
$$
D\circ D=G^{-1}\circ(G\circ G^{-1}\circ G)=D,
$$
所以 $D$ 传递，从而是第一投影上的等价图。对 $C$，对角线由 $(x,y)\in G$ 见证、对称性同上，而 $C\circ C=(G\circ G^{-1}\circ G)\circ G^{-1}=C$，故是第二投影上的等价图。

---
