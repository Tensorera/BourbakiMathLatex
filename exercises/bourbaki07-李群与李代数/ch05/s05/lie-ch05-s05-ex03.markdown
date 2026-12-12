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

a) \(d\) 是外次数 \(1\) 的分次导子，使用 \(d(\eta\theta)=d\eta\,\theta+(-1)^{\deg_{\wedge}\eta}\eta\,d\theta\)。选基 \(x_i\)，可写为 \(\sum_i x_i'\partial/\partial x_i\)，对外代数生成元作常数，故存在。生成元上的作用及分次 Leibniz 法则决定唯一性。定义也表明 \(d\) 与 \(G\) 作用交换。

b) \(P_i\) 在特征零下代数无关，故 Jacobian 行列式 \(J=\det(\partial P_i/\partial x_j)\ne0\)（等价地，其微分在分式域上是基）。所以 \(dP_i\) 在分式域上构成外次数 \(1\) 的基，各 \(\omega_I\) 是整个外代数的基，特别是在 \(S\) 上线性无关。因 \(d\) 与 \(G\) 交换，均为不变量。把 \(\omega\in E^G\) 在此分式域基上展开，唯一性使系数均为不变有理函数。乘以一个共同分母的 \(G\)-范数，便以不变多项式同时清除分母，给出题式。

c) 可先扩至代数闭包。对每个反射超平面 \(H\subset V^*\)，设逐点固定它的群阶为 \(e_H\)，由在一个余维一方向作用的本原特征值 \(\zeta\) 辨认为循环群。取线性坐标 \(x_H\)（在 \(H\) 上为零）使其乘 \(\zeta\)，其余坐标固定。故一个不变顶次外式的系数多项式，沿 \(x_H\) 的幂次 \(j\) 必满足 \(\zeta^{j+1}=1\)，因而整除条件为 \(x_H^{e_H-1}\) 整除系数。对所有不同 \(H\) 相乘都仍整除。\(dP_1\cdots dP_l=Jx_1'\cdots x_l'\) 本身不变；由命题 5，
\[
\deg J=\sum_i(p_i-1)=\#\{\text{伪反射}\}=\sum_H(e_H-1).
\]
故 \(J\) 正好是上述乘积差一个非零常数，任一不变顶次外式都可被它除尽。商因 \(G\)-不变性在 \(S^G\) 中。分式原在 \(K\) 上，在其代数闭包上为多项式也意味着在 \(K\) 上为多项式。

d) 可逐个外次数 \(r\) 论证。将 b) 的式乘以 \(\omega_J\)，其中 \(J\) 是某个 \(|I|=r\) 的补集。非零右项只有 \(\pm c_I\omega_{[1,l]}\)，而左边按 c) 是 \(a\) 乘以不变系数与同一顶次基元的积。因此 \(c_I\in aS^G\)。对每个 \(I\) 如此即得生成性；独立性由 b)。

e) \(P_i\) 的双次数为 \((p_i,0)\)，\(dP_i\) 为 \((p_i-1,1)\)。d) 的基允许每个 \(dP_i\) 出现零次或一次，于是每个 \(i\) 贡献 \(1+YX^{p_i-1}\)，对应多项式幂贡献 \((1-X^{p_i})^{-1}\)。相乘即得。

f) 在代数闭包上令 \(g\) 的特征值为 \(\lambda_i\)（有限阶且特征零，故可对角化）。对称幂给每个坐标的几何级数 \((1-X\lambda_i)^{-1}\)，外幂给 \(1+Y\lambda_i\)。乘积正是两个行列式之比。

g) 在每个双次数空间上取 Reynolds 投影的迹（即其像的维数）。与 e)、f) 合并得到题式；\(Y=0\) 时为对称不变量的 Molien 公式
\(\frac1q\sum_g\det(1-Xg)^{-1}=\prod_i(1-X^{p_i})^{-1}\)。

h) 令 \(Y=-1+T(1-X)\)。左边中 \(\lambda_i=1\) 的每个因子恰等于 \(T\)，其余因子在 \(X\to1\) 时趋 \(1\)。右边第 \(i\) 个因子在该极限给 \((p_i-1+T)/p_i\)，由一阶展开可见。命题 5 给 \(\prod_i p_i=q\)，所以乘以 \(q\) 得题式。

---
