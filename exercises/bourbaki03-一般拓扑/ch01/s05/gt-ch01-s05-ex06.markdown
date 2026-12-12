## 题面

设 S 是有理直线 Q 上把 Z 的所有点等同起来所得到的等价关系。试证 S 是闭的；并且若 U 是 Q 上的相等关系，则 $(\mathbf{Q} \times \mathbf{Q}) / (\mathbf{U} \times \mathbf{S})$ 到 $\mathbf{Q} \times (\mathbf{Q}/\mathbf{S})$ 上的典范双射不是同胚。

## 解答

记 $q:\mathbb Q\to\mathbb Q/S$。任何闭集的饱和是自身或与闭集 $\mathbb Z$ 的并，故 $S$ 闭。构造 $\mathbb Q^2$ 的一个闭饱和集 $F$，使 $(\mathrm{id}\times q)(F)$ 非闭。对每个整数 $n\ge2$ 取 $(0,1/n)$ 内无理数 $t_n$，以及正的有理数 $x_{n,m}\to t_n$。令
$$
F=\{(x_{n,m},\,n+1/(m+2)):n\ge2,\ m\ge1\}.
$$
各行在 $\mathbb R^2$ 中至多有一个额外极限点 $(t_n,n)$，它不在 $\mathbb Q^2$。在任有界的第二坐标范围只遇有限行，所以 $F$ 在 $\mathbb Q^2$ 中闭。第二坐标都非整数，故它已饱和。

点 $(0,q(0))$ 不在其像。若 $O\times V$ 是该点的乘积邻域，$O$ 含 $0$ 附近的有理数，$q^{-1}(V)$ 包含所有整数且是邻域。选 $n$ 足够大使得 $t_n$ 位于 $O$ 所含的实区间中，再选 $m$ 足够大使 $x_{n,m}\in O$、$n+1/(m+2)\in q^{-1}(V)$，便证明该点在像的闭包。另一方面 $F$ 的像在 $(\mathbb Q^2)/(U\times S)$ 中由商拓扑是闭的。因此典范双射不是同胚。

---
