## 题面

设 E、F 是域 K 上的两个向量空间，u、v 是 E 到 F 的两个线性映射。要使存在 E 的自同构 f 和 F 的自同构 g 使得 $v = g \circ u \circ f$ ，必要且充分的条件是 $\operatorname{rg}(u) = \operatorname{rg}(v)$ , $\dim(\operatorname{Ker}(u)) = \dim(\operatorname{Ker}(v))$ 与 $\dim(\operatorname{Coker}(u)) = \dim(\operatorname{Coker}(v))$ 。

## 解答

必要性来自与两个同构复合时核在 $E$ 内同构、像在 $F$ 内同构，因而余核也同构。

反向，在定义域为 $\ker u,\ker v$ 各取一个补空间 $E_u,E_v$。它们的维数同为给定的秩，核的维数也相等。于是取 $f\in\operatorname{Aut}E$ 分别把 $\ker v$、$E_v$ 同构到 $\ker u$、$E_u$。定义 $\operatorname{Im}u\to\operatorname{Im}v$ 的同构为
$$
v|_{E_v}\circ(f|_{E_v})^{-1}\circ(u|_{E_u})^{-1}.
$$
在 $F$ 中为两个像各取补空间，由余核维数相等，可任取其间的一个同构，并与上述映射作直和，得到 $g\in\operatorname{Aut}F$。在 $E_v$ 上依定义有 $guf=v$，在 $\ker v$ 上两边均为零；直和给出全体上的等式。

---
