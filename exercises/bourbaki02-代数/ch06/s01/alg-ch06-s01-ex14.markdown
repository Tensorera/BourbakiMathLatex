## 题面

证明：在半格序幺半群 M 中，

$$
\inf \left(x _ {i} + y _ {i}\right) \geqslant \inf \left(x _ {i}\right) + \inf \left(y _ {i}\right)
$$

对所有包含 n 项的有限序列 $(x_{i})$ , $(y_{i})$ 成立。推导出不等式

$$
(x + y) ^ {+} \leqslant x ^ {+} + y ^ {+}, \quad | x ^ {+} - y ^ {+} | \leqslant | x - y |
$$

在任何格序群中。

## 解答

对每个 $i$，$x_i\ge\bigwedge_j x_j$ 且 $y_i\ge\bigwedge_j y_j$，所以每个 $x_i+y_i$ 都以 $\bigwedge_j x_j+\bigwedge_j y_j$ 为下界，得到不等式。

$x^++y^+$ 同时支配 $x+y$ 与 $0$，故 $(x+y)^+\le x^++y^+$。又 $x\le y+(x-y)^+$，于是
$$
x^+\le (y+(x-y)^+)^+\le y^++(x-y)^+.
$$
交换 $x,y$，得到 $y^+-x^+\le(y-x)^+$。这两个上界都不超过 $|x-y|$，故 $|x^+-y^+|\le |x-y|$。

---
