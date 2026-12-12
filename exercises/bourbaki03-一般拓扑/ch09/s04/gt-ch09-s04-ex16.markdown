## 题面

对每个覆盖 $\Re$ （拓扑空间 $X$ 的），用 $V_{\Re}$ 表示诸集 $U \times U$ （$U \in \Re$）的并。覆盖 $\Re$ （$X$ 上的）称为均匀的，如果有一个邻域 $W$ （对角线 $\Delta$ 的，$X \times X$ 中的），使得覆盖 $(W(x))_{x \in X}$ 加细 $\Re$。称 $\Re$ 为可除的，如果有一个邻域 $W$ （$\Delta$ 的，在 $X \times X$ 中），使得 $\dot{W} \subset V_{\Re}$ 。 a) 证明 $X$ 的每个均匀开覆盖都是可除的[参看习题 19 b)]。

b) 设 $\Re$ 是 $X$ 的一个开覆盖，使得存在一个局部有限闭覆盖 $\mathfrak{S}$ （$X$ 的）加细 $\Re$。证明 $\Re$ 是均匀的。（对每个集 $A \in \mathfrak{S}$，设 $U_A$ 是 $\Re$ 中包含 $A$ 的一个集，并设 $V_A$ 是 $X \times X$ 中 $U_A \times U_A$ 与 $(X - A) \times (X - A)$ 的并；考虑集 $W = \bigcap_{A \in \mathfrak{S}} V_A$ 。）

## 解答

**a)** 题面的组成条件意为 $W\circ W\subset V_{\Re}$。若开覆盖均匀，取给定对角线邻域的小一号对称开邻域 $W$。每个 $W(y)$ 仍包含于某个覆盖成员。当 $(x,z)\in W\circ W$ 时，有 $y$ 使 $x,z\in W(y)$，故 $x,z$ 同属某个覆盖成员，即 $(x,z)\in V_{\Re}$。因此覆盖可除。

**b)** 各 $V_A$ 开且包含对角线。任取 $(x,y)$，可选乘积开邻域，使两坐标邻域合起来只遇到有限个 $A\in\mathfrak S$；于是此矩形包含于所有其余 $V_A$。因此 $\bigcap_A V_A$ 在各点附近仅需作有限交，故为开集。若 $x\in A$，则 $W(x)\subset U_A$，因为 $(x,z)\in V_A$ 只能落入 $U_A\times U_A$。每个 $x$ 都在某个 $A$ 中，所以各 $W(x)$ 组成的覆盖加细 $\Re$，即 $\Re$ 均匀。

---
