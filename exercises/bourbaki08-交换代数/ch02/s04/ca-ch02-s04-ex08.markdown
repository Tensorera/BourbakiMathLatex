## 题面

**第 8 题**

证明两个 Noether 空间的乘积是 Noether 空间。（若 X 与 Y 是 Noether 空间，A 是 $X \times Y$ 的一个开子集，证明：对所有 $x \in pr_{1}A$ ，存在 x 的一个开邻域 V，使得 $V \times A(x) \subset A$ ，并由此推出 A 是拟紧的。）

## 解答

若 $O\subseteq X\times Y$ 开，且 $x\in\operatorname{pr}_1(O)$，其纤维 $O(x)$ 是 $Y$ 的开子集，故拟紧。对每个 $y\in O(x)$，取包含 $(x,y)$ 并包含于 $O$ 的基本矩形。其第二坐标开集有限个即可覆盖 $O(x)$，将相应第一坐标开集取交得 $V$，有 $V\times O(x)\subseteq O$。

为证明 $O$ 拟紧，固定它的任意开覆盖。若无有限子覆盖，根据 $X,Y$ 的闭集降链条件，先取极小闭集 $F\subseteq X$，使对某个闭集 $G\subseteq Y$，$O\cap(F\times G)$ 无法被有限项覆盖，再为此 $F$ 取极小的这样的 $G$。在这一非空交中取一点与覆盖其的一项，可找相对开矩形 $U\times V\subseteq F\times G$ 包含此点且落在该项内。其补集包含于两块 $(F\setminus U)\times G$ 和 $F\times(G\setminus V)$。由两个极小性，在每块上限制 $O$ 均能用有限项覆盖；两有限覆盖再加该矩形所在的一项，给出矛盾。因此任意开 $O$ 拟紧，乘积为 Noether 空间。

---
