## 题面

设 $x, y, z, t$ 是半格序幺半群 $M$ 的元素，使得 $z \geqslant 0$ 且 $t \geqslant 0$ 。证明不等式

$$
\inf (x + z, y + t) + \inf (x, y) \geqslant \inf (x + z, y) + \inf (x, y + t).
$$

## 解答

展开右边得
$$
(2x+z)\wedge(x+y+z+t)\wedge(x+y)\wedge(2y+t).
$$
左边展开为 $(2x+z)\wedge(x+y+z)\wedge(x+y+t)\wedge(2y+t)$。第二、三项都不小于 $x+y$，第一、四项与右边相同，故右边是左边四项的一个下界，得到所求不等式。

---
