## 题面

设 E 是一个集合， $A \subset E \times E$ 与 $(x, y) \mapsto x \top y$ , $(x, y) \in A$ 是 E 上的一个未必处处有定义的内部合成律。给定 E 的两个子集 X 与 Y，令 $X \top Y$ 表示 E 的形如 $x \top y$ （其中 $x \in X$ , $y \in Y$ 且 $(x, y) \in A$ ）的元素所成的集合。这样就在 $\mathfrak{P}(E)$ 上定义了一个处处有定义的合成律。

若 $(\mathbf{X}_{\alpha})_{\alpha \in \mathbf{A}}$ 与 $(\mathbf{Y}_{\beta})_{\beta \in B}$ 是 E 的子集的任意两个族，则

$$
\left(\bigcup_ {\alpha \in A} X _ {\alpha}\right) \top \left(\bigcup_ {\beta \in B} Y _ {\beta}\right) = \bigcup_ {(\alpha , \beta) \in A \times B} (X _ {\alpha} \top Y _ {\beta}).
$$

## 解答

为区分定义域和指标集，记原合成律的定义域为 $D\subseteq E\times E$，两族的指标集分别为 $I,J$。对任意 $X,Y\subseteq E$，$X\top Y$ 是 $D\cap(X\times Y)$ 在原合成映射下的像，因此总是一个确定的 $E$ 的子集，包括该交集为空的情形。

一个元素 $t$ 属于左边，当且仅当存在 $x\in\bigcup_{\alpha\in I}X_\alpha$ 和 $y\in\bigcup_{\beta\in J}Y_\beta$，使得 $(x,y)\in D$ 且 $t=x\top y$。这里关于 $x,y$ 的归属等价于存在 $\alpha\in I,\beta\in J$ 使 $x\in X_\alpha,y\in Y_\beta$。因此同一条件恰好表示 $t\in X_\alpha\top Y_\beta$ 对某个 $(\alpha,\beta)\in I\times J$ 成立，也就是 $t$ 属于右边。

---
