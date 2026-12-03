## 题面

**第 3 题** ¶

设 K 是一个特征为零的域，V 是 K 上一个有限维 l 的向量空间，G 是 GL(V) 的一个由伪反射生成的子群。置 q = Card(G)；用 S（相应地，L）表示 V 的对称代数（相应地，外代数）。若 $x \in V$，用 x（相应地，$x'$）表示它在 S（相应地，L）中的典范像。

**a)** 设 $E = S \otimes L$ 是 S 与 L 的张量积。证明 E 上存在唯一的导子 d，使得 $dx = x'$ 且 $dx' = 0$ 对所有 $x \in V$ 成立。

**b)** 设 $S^{G}$ 是 G 的对称不变元代数，$P_{1},\ldots,P_{l}$ 是 $S^{G}$ 中使 $S^{G}=K[P_{1},\ldots,P_{l}]$ 的齐次元素。对每个子集 $I=\{i_{1},\ldots,i_{r}\}$（$[1,l]$ 的、满足 $i_{1}<\cdots<i_{r}$ 的子集），置

$$
\omega_ {\mathrm{I}} = d \mathrm{P} _ {i _ {1}} \dots d \mathrm{P} _ {i _ {r}}.
$$

证明诸 $\omega_{I}$ 在 S 上线性无关，且都属于 E 中由在 G 下不变的元素组成的子代数 $E^{G}$。由此推出，对所有 $\omega \in E^{G}$，存在 $a, c_{I} \in S^{G}$，其中 $a \neq 0$，使得

$$
a \omega = \sum_ {\mathrm{I}} c _ {\mathrm{I}} \omega_ {\mathrm{I}}.
$$

$c)$ 证明 $\mathrm{E}^{\mathrm{G}}$ 中包含在 $S\otimes \bigwedge^{l}\mathrm{V}$ 中的每个元素都形如 $c.dP_{1}\ldots dP_{l}$，其中 $c\in S^{\mathrm{G}}$。（应用 Prop. 5。）

**d)** 证明诸 $\omega_{I}$ 构成 $S^{G}$-模 $E^{G}$ 的基。（用 b) 的记号，把关系式 $a\omega = \sum_{I} c_{I}\omega_{I}$ 的两边乘以一个元素 $\omega_{J}$，并应用 c)；由此推出，若 I 是 J 的余集，则 a 整除 $c_{I}$；从而 $^{9}$ 诸 $\omega_{I}$ 生成 $E^{G}$。）

**e)** 设 $S_{n}$（相应地，$L_{m}$）是 $S$（相应地，$L$）的 $n$ 次（相应地，$m$ 次）齐次分量。置

$$
\begin{array}{r l r} & & {\mathrm{E} _ {n, m} = \mathrm{S} _ {n} \otimes \mathrm{L} _ {m}, \quad \mathrm{E} _ {n, m} ^ {\mathrm{G}} = \mathrm{E} ^ {\mathrm{G}} \cap \mathrm{E} _ {n, m}, \quad a _ {n, m} = \dim \mathrm{E} _ {n, m} ^ {\mathrm{G}},} \\ & & {a (\mathrm{X}, \mathrm{Y}) = \sum_ {n, m \geqslant 0} a _ {n, m} \mathrm{X} ^ {n} \mathrm{Y} ^ {m}.} \end{array}
$$

利用 $d$ )，证明公式

$$
a (\mathrm{X}, \mathrm{Y}) = \prod_ {i = 1} ^ {l} \frac {1 + \mathrm{Y} . \mathrm{X} ^ {p _ {i} - 1}}{1 - \mathrm{X} ^ {p _ {i}}},
$$

其中 $p_{i} = \deg(P_{i})$。

$f)$ 若 $g \in \mathbf{G}$，用 $\operatorname{Tr}_{n,m}(g)$ 表示 $\mathbf{E}_{n,m}$ 的、由 $g$ 所定义的自同构的迹；置

$$
\operatorname{Tr} (\mathrm{X}, \mathrm{Y}) (g) = \sum_ {n, m \geqslant 0} \operatorname{Tr} _ {n, m} (g) \mathrm{X} ^ {n} \mathrm{Y} ^ {m}.
$$

证明

$$
\operatorname{Tr} (X, Y) (g) = \frac {\det (1 + Y g)}{\det (1 - X g)}.
$$

**g)** 设 $q = \operatorname{Card}(\mathbf{G})$。证明

$$
\frac {1}{q} \sum_ {g \in G} \operatorname{Tr} (X, Y) (g) = a (X, Y),
$$

即

$$
\frac {1}{q} \sum_ {g \in G} \frac {\det (1 + Y g)}{\det (1 - X g)} = \prod_ {i = 1} ^ {l} \frac {1 + Y . X ^ {p _ {i} - 1}}{1 - X ^ {p _ {i}}}.
$$

（利用下列结果：若 $\mathbf{G}$ 作用在一个有限维向量空间 $\mathbf{E}$ 上，则 $\mathbf{E}$ 中在 $\mathbf{G}$ 下不变的元素所成空间的维数等于 $\frac{1}{q}\sum_{g\in \mathbf{G}}\mathrm{Tr}_{\mathbf{E}}(g).$）

当 Y = 0 时这个公式给出什么？

**h)** 对任何整数 $p \geqslant 0$，设 $H_{p}$ 是 G 中以 1 为重数 p 的特征值的元素 $g \in G$ 组成的集合。~设 $h_{p} = \text{Card}(H_{p})$。证明公式

$$
\sum_ {p = 0} ^ {l} h _ {p} \mathbf {T} ^ {p} = \prod_ {i = 1} ^ {l} (p _ {i} - 1 + \mathbf {T}).
$$

（在上面的 $g$ ) 中的公式里，把 $Y$ 换成 $-1 + T(1 - X)$，然后在所得结果中置 $X = 1$。若 $g \in H_p$，则项 $\operatorname{Tr}(X, Y)(g)$ 变成 $T^p$。）

## 解答

---
