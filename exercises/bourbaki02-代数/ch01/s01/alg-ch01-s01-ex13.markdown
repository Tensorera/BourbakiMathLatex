## 题面

证明在律 $(\mathbf{X}, \mathbf{Y}) \mapsto \mathbf{X} \circ \mathbf{Y}$ （ $E \times E$ 的子集之间）下，中心是由 $\varnothing$ 与对角线组成的集合。

## 解答

记 $\Delta=\{(x,x):x\in E\}$。$\Delta$ 是关系复合的单位元，$\varnothing$ 是吸收元，因此都与每个关系可交换。

设 $R$ 在中心。任取 $(u,v)\in R$，令 $D_u=\{(u,u)\}$。因为 $(u,v)\in R\circ D_u=D_u\circ R$，而 $D_u\circ R$ 中每个有序对的第二坐标都是 $u$，故 $v=u$。于是 $R\subseteq\Delta$。

若 $R$ 非空，固定 $(u,u)\in R$。对任意 $v\in E$，取关系 $T=\{(u,v)\}$。有 $(u,v)\in T\circ R$，于是 $(u,v)\in R\circ T$。按复合的定义，这要求 $(v,v)\in R$。因此 $\Delta\subseteq R$，故 $R=\Delta$。当 $E=\varnothing$ 时，$\Delta$ 与 $\varnothing$ 重合，结论仍成立。

---
