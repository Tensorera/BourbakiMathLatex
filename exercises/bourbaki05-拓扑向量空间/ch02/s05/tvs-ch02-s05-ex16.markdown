## 题面

设 A 是 $R^{n}$ 中有内点的紧集。证明：若 A 的每个边界点都位于 A 的至少一个支承超平面上，则 A 是凸的。（得出矛盾：证明若 x 与 y 是 A 中两点，使以 x、y 为端点的线段不含于 A，而 z 是 A 的不位于该线段上的内点，则在以 x、y、z 为顶点的三角形中存在 A 的一个异于 x 与 y 的边界点。）

## 解答

令 $K=\operatorname{conv}A$。每个 $A$ 的支承超平面也支承 $K$，故假设给出 $\partial A\subset\partial K$。若 $A\ne K$，取 $a\in\operatorname{int}A$、$b\in K\setminus A$。连接两点的线段从 $a$ 出发首次离开 $A$ 的临界点 $c$ 属于 $\partial A$，且因 $A$ 闭、$b\notin A$，此点严格位于线段两端之间。但 $a\in\operatorname{int}K$，与任一 $K$ 点相连的开线段都在 $\operatorname{int}K$，所以 $c\in\operatorname{int}K$，矛盾。

---
