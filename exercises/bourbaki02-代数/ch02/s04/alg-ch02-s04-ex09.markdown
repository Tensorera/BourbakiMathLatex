## 题面

设 A 为一个环，C 为其中心，E 为右 A-模，F 为左 A-模，且 $E^{*}$ , $F^{*}$ 分别为 E 和 F 的对偶。从 $E^{*} \otimes_{C} F^{*}$ 到 A 中的加性映射 f 称为双重线性的，如果 $f(aw) = af(w)$ 和 $f(wa) = f(w)a$ 对所有 $w \in E^{*} \otimes_{C} F^{*}$ 以及所有 $a \in A$ 成立。证明：存在且仅存在一个 C-线性映射 $\phi$ （从 $E \otimes_{A} F$ 到由 $E^{*} \otimes_{C} F^{*}$ 到 A 中的双重线性映射组成的 C-模 L 中的），使得

$$
(\phi (x \otimes y)) (x ^ {*} \otimes y ^ {*}) = \langle x ^ {*}, x \rangle \langle y, y ^ {*} \rangle
$$

对所有 $x \in \mathbf{E}, y \in \mathbf{F}, x^{*} \in \mathbf{E}^{*}, y^{*} \in \mathbf{F}^{*}$ 成立。若 $\mathbf{E}$ 和 $\mathbf{F}$ 是有限生成的投射模，则 $\phi$ 是双射。

## 解答

将 $E^*$ 视为左 $A$-模、$F^*$ 视为右 $A$-模。对 $x,y$，表达式 $x^*(x)y^*(y)$ 关于 $x^*,y^*$ 对 $C$ 平衡，且其诱导映射对两边的 $A$ 作用线性。它又关于 $x,y$ 分别可加且对 $A$ 平衡，因为
$$
x^*(xa)y^*(y)=x^*(x)a\,y^*(y)=x^*(x)y^*(ay).
$$
由两个张量积的泛性质得到唯一的 $\phi$，并且它保持中心 $C$ 的标量。

若 $E,F$ 均有限生成投射，取右、左对偶基分别满足 $x=\sum_i e_i e_i^*(x)$、$y=\sum_j f_j^*(y) f_j$。对任一题中的双线性映射 $b$，令
$$
z_b=\sum_{i,j}e_i\otimes b(e_i^*\otimes f_j^*) f_j.
$$
由于 $x^*=\sum_i x^*(e_i)e_i^*$、$y^*=\sum_j f_j^*y^*(f_j)$，双边线性给出 $\phi(z_b)(x^*\otimes y^*)=b(x^*\otimes y^*)$。反之，若 $b=\phi(x\otimes y)$，代入并把 $e_i^*(x)$ 由第二因子移至第一因子，得到 $z_b=x\otimes y$。线性延拓到任意张量，证明两构造互逆。

---
