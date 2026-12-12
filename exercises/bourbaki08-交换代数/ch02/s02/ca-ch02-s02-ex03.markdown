## 题面

**第 3 题**

设 $S = Z^{*}$ （即 $\{0\}$ 在 Z 中的补集），p 是一个整数 >1 ，M 是诸模 $Z/p^{n}Z$ （ $n \in N$ ）的直和所成的 Z-模。证明尽管 M 是忠实的 Z-模，却有 $S^{-1}M = 0$ ，而且典范映射

$$
\mathrm{S} ^ {- 1} \operatorname{End} _ {\mathbf {z}} (\mathrm{M}) \rightarrow \operatorname{End} _ {\mathrm{s} ^ {- 1} \mathbf {z}} (\mathrm{S} ^ {- 1} \mathrm{M})
$$

不是单射的。

## 解答

$M$ 的零化理想为 $\bigcap_n p^n\mathbb Z=0$，故忠实。但其每个元素只有有限个非零分量，因而被某个 $p^k\in S$ 湮灭。所以 $S^{-1}M=0$。在左边的局部化自同态环中，$\operatorname{id}_M/1\ne0$，因为若某个非零整数 $s$ 消去 $\operatorname{id}_M$，它就湮灭整个忠实的 $M$。可是该元素在右边为零，故映射不单射。

---
