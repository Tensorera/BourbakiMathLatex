## 题面

一个图 $\mathbf{G}$ 是函数性的当且仅当对于每一对图 $\mathbf{H}, \mathbf{H}'$ 我们拥有 $(\mathbf{H} \cap \mathbf{H}') \circ \mathbf{G} = (\mathbf{H} \circ \mathbf{G}) \cap (\mathbf{H}' \circ \mathbf{G})$ .

## 解答

左边总包含于右边所述的交。若 $G$ 单值，$(x,z)$ 属于右边时，有两个中间点 $y,y'$，使 $x$ 经 $G$ 分别到达它们，并且它们分别经 $H,H'$ 到达 $z$。由单值性 $y=y'$，故同一中间点适用于 $H\cap H'$，得到反包含。若 $G$ 不单值，取 $(x,y),(x,y')\in G$、$y\ne y'$，再任取 $z$ 和 $H=\{(y,z)\}$、$H'=\{(y',z)\}$。此时 $(x,z)$ 属于右侧，左侧则为空，矛盾。

---
