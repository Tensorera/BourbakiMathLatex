## 题面

(a) 给定集合 E，设 $\Phi$ 为 E 的任意子集到 E 中的映射所成的集合；若 f、g、h 是 $\Phi$ 的三个元素，证明若复合 $(f \circ g) \circ h$ 有定义，则 $f \circ (g \circ h)$ 也有定义，但反之不成立；若这两个复合都有定义，则它们相等。

(b) 设 $\mathfrak{F}$ 是 $E$ 的一族非空子集，其中任意两个都无公共元素，并令 $\Psi$ 为 $\Phi$ 的由 $\mathfrak{F}$ 中一个集合到 $\mathfrak{F}$ 中一个集合上的双射映射所组成的子集。证明：在由律 $f \circ g$ 在 $\Psi$ 上诱导的律下，习题3(a)的条件成立。

## 解答

**(a)** 记 $D_f$ 为 $f$ 的定义域，$\operatorname{im} f$ 为其像。题中的部分合成律要求 $f\circ g$ 在 $g$ 的整个定义域上有定义，即 $\operatorname{im} g\subseteq D_f$，此时 $D_{f\circ g}=D_g$。所以 $(f\circ g)\circ h$ 有定义恰当且仅当

$$
\operatorname{im} g\subseteq D_f,\qquad \operatorname{im} h\subseteq D_g.
$$

在这两个条件下，$g\circ h$ 存在且其像包含于 $\operatorname{im} g\subseteq D_f$，故 $f\circ(g\circ h)$ 也存在。两者的定义域均为 $D_h$，在其中每一点 $t$ 处的值均为 $f(g(h(t)))$。

逆命题的反例可取 $E=\{0,1\}$，$f=h=\mathrm{id}_{\{0\}}$，$g=\mathrm{id}_E$，把这三个函数都视为取值于 $E$。此时 $g\circ h=h$，所以 $f\circ(g\circ h)$ 有定义。由于 $1\in\operatorname{im}g$ 而 $1\notin D_f$，$f\circ g$ 无定义。

**(b)** 写 $f:F_0\to F_1$、$g:G_0\to G_1$、$h:H_0\to H_1$，这些都是 $\mathfrak F$ 中集合之间的双射。由于 $\mathfrak F$ 的成员两两不交且非空，$f\circ g$ 有定义当且仅当 $G_1=F_0$，此时它是 $G_0$ 到 $F_1$ 的双射。类似地，$g\circ h$ 有定义当且仅当 $H_1=G_0$，此时它是 $H_0$ 到 $G_1$ 的双射。故两种加括号的合成都恰在 $G_1=F_0$ 且 $H_1=G_0$ 时有定义。由 (a)，此时两值相等。

---
