## 题面

(a) 设 E 是一个预序集，且设 S\{x, y\} 是 E 上的一个等价关系。设 R\{X, Y\} 表示关系“X ∈ E/S 且 Y ∈ E/S，且对每个 x ∈ X，存在 y ∈ Y 使得 x ≤ y”。证明 R 是 E/S 上的预序关系，称为关系 x ≤ y 关于 S 的商。集合 E/S 赋以该预序关系后，称为（按语言习惯的滥用；参见第四章第2节第6号）预序集 E 关于 S 的商。

(b) 让 $\varphi$ 为E到E/S上的典范映射。证明若 $g$ 是从预序商集E/S到预序集F的一个映射，使得 $g \circ \varphi$ 是递增映射，则 $g$ 是递增映射。映射 $\varphi$ 是递增的，当且仅当 S 满足以下条件：

(C) 
关系 $x \leqslant y$ 并且 $x \equiv x' \pmod{S}$ 在 $E$ 中蕴含存在 $y' \in E$ 使得 $y \equiv y' \pmod{S}$ 并且 $x' \leqslant y'$ .

如果满足此条件，则称等价关系 S 与预序关系 $x \leqslant y$ （在 x 和 y 上）弱相容。每一个与预序关系 $x \leqslant y$ （在 x 上）相容的等价关系 S （第二章，§6，第3号）更是（在x和y上）与该关系弱相容。

(c) 让 $E_{1}$ 和 $E_{2}$ 是两个预序集。证明如果 $S_{1}$ 是等价关系 $pr_{1}z = pr_{1}z'$ （在 $E_{1} \times E_{2}$ 上），那么 $S_{1}$ 在 $z$ 和 $t$ 中与乘积预序关系 $z \leqslant t$ （$\mathbf{E}_1 \times \mathbf{E}_2$ 上的）是弱相容的（但通常与这个关系在 $z$ 或 $t$ 中单独地并不相容）；此外，如果 $\varphi_1$ 是从 $\mathbf{E}_1 \times \mathbf{E}_2$ 到 $(\mathbf{E}_1 \times \mathbf{E}_2)/\mathbf{S}_1$ 上的典范映射，并且如果 $\mathrm{pr}_1 = f_1 \circ \varphi_1$ 是 $\mathrm{pr}_1$ 关于等价关系 $\mathbf{S}_1$ 的典范分解，那么 $f_1$ 是从 $(\mathbf{E}_1 \times \mathbf{E}_2)/\mathbf{S}_1$ 到 $\mathbf{E}_1$ 上的一个同构。

(d) 在(a)的假设下，设E是一个有序集，并假设满足以下条件：

(C') 关系 $x \leqslant y \leqslant z$ 并且 $x \equiv z \pmod{S}$ 在 E 中蕴含 $x \equiv y \pmod{S}$ .

证明 $\mathbf{R}\{\mathbf{X},\mathbf{Y}\}$ 则是 $\mathbf{X}$ 与 $\mathbf{Y}$ 之间的一个序关系（在 $\mathbf{E} / \mathbf{S}$ 上）。

(e) 给出一个具有四个元素的全序集 E 以及 E 上的一个等价关系 S 的例子，使得条件 (C) 和 (C') 均不满足，但 E/S 是一个有序集。

(f) 设E是一个有序集，令f为从E到有序集F的递增映射，且令 $S\{x,y\}$ 为等价关系 $f(x)=f(y)$ 在 E 上。则条件 $(\mathbf{C}')$ 得到满足。此外，条件(C)成立当且仅当这些关系 $x\leqslant y$ 并且 $f(x)=f(x')$ 意味着存在 $y'\in E$ 使得 $x'\leqslant y'$ 并且 $f(y)=f(y')$ . 设 $f=g\circ\varphi$ 是 f 的典范分解。那么 g 是从 E/S 到 $f(\mathbf{E})$ 上的一个同构，当且仅当此条件满足，并且此外，关系 $f(x)\leqslant f(y)$ 蕴含存在 $x',y'$ 使得 $f(x)=f(x')$ , $f(y)=f(y')$ ，以及 $x'\leqslant y'$ .

## 解答

记商关系为 $X\preceq Y$，其含义是对每个 $x\in X$ 有 $y\in Y$ 使 $x\le y$。

**(a)** 取 $y=x$ 得自反性。若 $X\preceq Y\preceq Z$，对任意 $x\in X$ 可先选 $y\in Y$ 大于等于 $x$，再选 $z\in Z$ 大于等于 $y$。传递性给出 $x\le z$，故 $X\preceq Z$。

**(b)** 若 $X\preceq Y$，取任意 $x\in X$，并选 $y\in Y$ 使 $x\le y$。由 $g\varphi$ 递增得 $g(X)\le g(Y)$。又 $\varphi$ 递增的定义恰要求当 $x\le y$ 时，$[x]$ 的每个 $x'$ 均能在 $[y]$ 中找到上界 $y'$，这就是 (C)。若 $S$ 与关系在第一变量上相容，可直接取 $y'=y$，因此弱相容。

**(c)** 在 $E_1\times E_2$ 中，若 $(a,b)\le(c,d)$，另取同第一坐标的 $(a,b')$，则 $(a,b')\le(c,b')$，而 $(c,b')$ 与 $(c,d)$ 同第一坐标。这验证 (C)。若 $E_2$ 非空，类恰为 $\{a\}\times E_2$，两个类有 $\preceq$ 当且仅当其第一坐标有 $\le$。因此 $f_1$ 是序同构。逐变量相容一般不成立，例如 $E_2=\{0<1\}$、第一坐标固定，改变第一或第二个有序对的第二坐标可将成立的比较变成不成立。若允许 $E_2=\varnothing$、$E_1\ne\varnothing$，商为空，题中的满同构需要补上 $E_2\ne\varnothing$。

**(d)** 若 $X\preceq Y$ 且 $Y\preceq X$，选出 $x\in X,y\in Y,z\in X$ 使 $x\le y\le z$。由 (C') 得 $x\equiv y$，所以 $X=Y$，即反对称性。

**(e)** 取 $1<2<3<4$，类为 $X=\{1,4\}$、$Y=\{2,3\}$。用 $1\le2\le4$ 看出 (C') 失败，用 $1\le2$ 而 $4\equiv1$ 看出 (C) 失败。仍有 $Y\preceq X$，因为 $4$ 是 $Y$ 两元的上界，但 $X\npreceq Y$，故商为两元全序集。

**(f)** 若 $x\le y\le z$ 且 $f(x)=f(z)$，反对称性给出 $f(y)=f(x)$，所以 (C') 成立。把等价类条件写为像相等，(C) 正好是题中第一项条件。诱导映射 $g$ 是双射且递增。若它是序同构，$\varphi=g^{-1}f$ 递增，得到 (C)，而由 $f(x)\le f(y)$ 又得 $[x]\preceq[y]$，因此存在题中的可比较代表。反过来，假设这两个条件。当 $f(x)\le f(y)$ 时先取可比较代表 $x'\le y'$，再用 (C) 将 $x'$ 换为 $[x]$ 中任一给定元素，便得 $[x]\preceq[y]$。故 $g^{-1}$ 也递增。

---
