## 题面

设 X 是拓扑空间，A 是 $X \times \overline{R}$ 的一个闭子集。试证：映射 $x \to \inf(A(x))$ （ $pr_{1}A$ 到 $\overline{R}$ 中的）是下半连续的。反之，若 $f: X \to \overline{R}$ 是下半连续函数，则 $X \times \overline{R}$ 的子集 B（由对 $(x, y)$ （满足 $y \geqslant f(x)$ ）组成）在 $X \times \overline{R}$ 中是闭的。

## 解答

令 $P=\operatorname{pr}_1 A$。对 $x\in P$，非空的 $A(x)$ 为紧闭集，故其下确界属于自身。于是 $\{x\in P:\inf A(x)\le t\}$ 是闭集 $A\cap(X\times[-\infty,t])$ 的第一投影。因第二因子紧，该投影在 $X$ 中闭，因而所给函数下半连续。

反过来，若 $(x_0,y_0)$ 满足 $y_0<f(x_0)$，取实数 $t$ 介于二者之间。开集 $\{f>t\}\times[-\infty,t)$ 是该点的邻域且与题中的上图集不交，故上图集闭。

---
