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

---
