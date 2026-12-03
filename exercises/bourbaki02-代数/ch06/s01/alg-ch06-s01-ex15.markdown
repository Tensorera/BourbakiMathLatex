## 题面

证明：

$$
\left| x ^ {+} - y ^ {+} \right| + \left| x ^ {-} - y ^ {-} \right| = | x - y |
$$

在格序群中（注意 $x - y \leqslant |x - y|$ 与 $|x| - |y| \leqslant |x - y|$ ）。

## 解答

格序群中，平移保持上确界，所以
$$
|u|+|v|=(u\vee(-u))+(v\vee(-v))
=|u+v|\vee|u-v|.
$$
取 $u=x^+-y^+$、$v=x^--y^-$，则 $u-v=x-y$、$u+v=|x|-|y|$。三角不等式在交换 $x,y$ 前后给出 $\bigl||x|-|y|\bigr|\le |x-y|$。代入第一式，便得到所需等式。

---
