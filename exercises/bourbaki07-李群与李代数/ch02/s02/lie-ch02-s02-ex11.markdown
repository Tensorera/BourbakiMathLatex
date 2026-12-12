## 题面

**第 11 题** ¶

设 Y 和 Z 是两个不相交的集合（Y 带有全序），令 $X = Y \cup Z$ 且 $l = L(X)$。令 $a_{Y}$ 为由 Z 和 [l, l] 生成的 l 的子模；它是李代数 l 的一个理想。我们拟显式求出 $a_{Y}$ 的一个基本族。

令 $\mathbf{M}$ 为 $\mathbf{Y}$ 上有限支撑的正整数值函数的集合。若 $m\in \mathbf{M}$，用 $\theta^m$ 表示由下式给出的 l 的自同态：

$$
\theta^ {m} = \prod_ {y \in Y} (a d y) ^ {m (y)},
$$

其中乘积按 Y 上给定的序关系进行。令 $\mathfrak{S}$ 表示 $\mathbf{Y} \times \mathbf{M}$ 的子集，它由满足下述条件的有序对 $(u, m)$ 构成：存在 $y \in \mathbf{Y}$ 使得 $y > u$ 且 $m(y) \geqslant 1$。证明元素

$$
\theta^ {m} (u) \quad \text { for } \quad (u, m) \in \mathfrak {S} \quad \text { and } \quad \theta^ {m} (z) \quad \text { for } \quad (z, m) \in Z \times M
$$

构成李代数 $\mathfrak{a}_{\mathbf{Y}}$ 的一个基本族。

（将问题归结为 Y 有限的情形，并按 Card(Y) 归纳。将命题 10 的推论应用于 Y 的最大元 y，并将归纳假设应用于 $Y = \{y\}$。）

## 解答

这里 $m$ 的值为非负整数，允许空支撑。乘积按 $Y$ 的递增顺序从左到右排列，故最大字母的伴随算子先作用。原理想 $\mathfrak a_Y$ 是映到以 $Y$ 为基的交换李代数的典范映射的核。

先设 $Y$ 有限。若 $Y$ 为空，该理想是 $L(Z)$，结论成立。令 $y=\max Y$、$Y'=Y\setminus\{y\}$。使用命题 10 的推论，$L(X)$ 是 $Ky$ 与自由理想 $L(X')$ 的模直和，其中
$$
X'=Y'\ \sqcup\ Z',\qquad
Z'=\{(\operatorname{ad}y)^j z:z\in Z,\ j\ge0\}
 \ \sqcup\ \{(\operatorname{ad}y)^j u:u\in Y',\ j\ge1\}.
$$
这些集合按基本族的标记理解。映到以 $Y$ 为基的交换代数时，$y$ 映到其基向量，且 $L(X')$ 的像只含 $Y'$ 的方向。因此 $\mathfrak a_Y$ 恰是在 $L(X')$ 中杀掉 $Z'$、并使 $Y'$ 交换的映射之核。

将归纳假设用于 $(Y',Z')$。其第一类基本元是 $\theta^{m'}(u)$，$u\in Y'$ 且有 $v>u$ 的 $m'(v)>0$，对应题中 $m(y)=0$ 的第一类。第二类是 $\theta^{m'}(z')$。若 $z'=(\operatorname{ad}y)^jz$，正好给题中的 $Z$ 类，且 $m(y)=j$；若 $z'=(\operatorname{ad}y)^ju$、$u\in Y'$、$j\ge1$，正给 $m(y)>0$ 的第一类，因为 $y>u$。没有以 $y$ 为内层字母的第一类元素。故所列正是完整基本族。

一般 $Y$ 时，每个元素和每个有限的关系都落在某个由有限多个 $Y$ 字母及所需 $Z$ 字母生成的自由子代数中。限制到这个子代数后，交换化映射和该式的基本族都相容。有限情形同时给出生成性与无关系性，故无限情形也成立。

---
