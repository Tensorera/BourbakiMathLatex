## 题面

设 E, F, G, H 是 K 上的四个向量空间，且 $u: E \rightarrow F$ , $v: F \rightarrow G$ , $w: G \rightarrow H$ 三个线性映射。证明

$$
\operatorname{rg} (v \circ u) + \operatorname{rg} (w \circ v) \leqslant \operatorname{rg} (v) + \operatorname{rg} (w \circ v \circ u).
$$

## 解答

令 $U=\operatorname{Im}(vu)$、$V=\operatorname{Im}v$，则 $U\subseteq V$。记 $N=\ker w$。对 $w|_U$ 和 $w|_V$ 分别用维数公式，
$$
\dim U=\dim w(U)+\dim(U\cap N),\qquad
\dim V=\dim w(V)+\dim(V\cap N).
$$
由于 $\dim(U\cap N)\le\dim(V\cap N)$，对两个等式以基数加法比较，得到 $\dim U+\dim w(V)\le\dim V+\dim w(U)$，就是题面的不等式，不需要作基数相减。

---
