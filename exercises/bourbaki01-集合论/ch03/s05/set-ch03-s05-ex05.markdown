## 题面

\* (a) 设 E 是一个分配格，f 是 E 到交换半群 M（加法记号）的一个映射，使得

$$
f (x) + f (y) = f (\sup (x, y)) + f (\inf (x, y))
$$

对于所有的 $x, y$ （在 $\mathbf{E}$ 中）。证明对每个有限子集 $\mathbf{I}$ （$\mathbf{E}$ 的子集）我们拥有

$$
\begin{array}{r l} f (\sup (I)) + \sum_ {2 n \leqslant \operatorname{Card} (I)} & \left(\sum_ {H \subset I, \operatorname{Card} (H) = 2 n} f (\inf (H))\right) \\ & = \sum_ {2 n + 1 \leqslant \operatorname{Card} (I)} \left(\sum_ {H \subset I, \operatorname{Card} (H) = 2 n + 1} f (\inf (H))\right) \end{array}
$$

（通过对 Card (I) 进行归纳。）*

(b) 特别地，设 A 是一个集合，设 $(\mathbf{B}_i)_{i\in \mathbf{I}}$ 是 A 的有限子集的一个有限族，并设 B 为诸子集 $\mathbf{B}_i$ 的并。对于I的每个子集H，令 $\mathbf{B}_{\mathbf{H}} = \bigcap_{i\in \mathbf{H}}\mathbf{B}_i$ . 证明

$$
\begin{array}{r l} \operatorname{Card} (\mathrm{B}) + \sum_ {2 n \leqslant \operatorname{Card} (\mathrm{I})} & \left(\sum_ {\operatorname{Card} (\mathrm{H}) = 2 n} \operatorname{Card} \left(\mathrm{B} _ {\mathrm{H}}\right)\right) \\ & = \sum_ {2 n + 1 \leqslant \operatorname{Card} (\mathrm{I})} \left(\sum_ {\operatorname{Card} (\mathrm{H}) = 2 n + 1} \operatorname{Card} \left(\mathrm{B} _ {\mathrm{H}}\right)\right). \end{array}
$$

## 解答

---
