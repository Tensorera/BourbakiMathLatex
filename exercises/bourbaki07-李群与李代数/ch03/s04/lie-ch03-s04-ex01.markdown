## 题面

**第 1 题**

设 G 是一个李群, H 是 G 的正规李拟子群, $\pi$ 是从 G 到 G/H 的典范映射. 在 G/H 上存在唯一的李群结构, 具有如下性质: 对于从 G/H 到李群 G' 的同态 $\theta$, $G'$ 是李群态射当且仅当 $\theta \circ \pi$ 是李群态射. 此外, L(G/H) 典范地同构于 L(G)/L(H). (令 Q 为满足 L(Q) = L(G)/L(H) 的李群芽. 证明必要时缩小 Q 后, Q 可识别为 G/H 中 0 的一个开邻域, 从而 §1 的命题 18 可应用于 G/H.)

## 解答

记 $\mathfrak g=L(G)$、$\mathfrak h=L(H)$。正规性使闭子空间 $\mathfrak h$ 成为理想，故 Banach 商 $\mathfrak q=\mathfrak g/\mathfrak h$ 具有连续李括号。取其 Hausdorff 李群芽 $Q$。在单位附近，$G$ 有指数坐标，群乘法由 BCH 级数给出，而 $H$ 在该坐标中恰为 $\mathfrak h$ 的局部片（李拟子群定义与指数的自然性）。因此对足够小的 $x,y\in\mathfrak g$，
$$
\exp(x)H=\exp(y)H
\quad\Longleftrightarrow\quad
H(-x,y)\in\mathfrak h
\quad\Longleftrightarrow\quad
\bar x=\bar y\text{ 在 }\mathfrak q.
$$
最后一步使用 BCH 向商的自然性与局部群中逆元为负号。故 $\exp(x)H\mapsto\bar x$ 将 $G/H$ 中一个单位邻域识别为 $\mathfrak q$ 的开邻域：线性商以及群商映射都是开映射。该识别保持定义域足够小的乘法与逆。任一 $G/H$ 元素的局部共轭在此坐标中是其提升的 $\operatorname{Ad}$ 在线性商上的诱导，因而解析。§1 命题 18 于是赋予 $G/H$ 相容的李群结构，且 $\pi$ 在该坐标中为线性商，李代数正是 $\mathfrak q$。

若 $\theta\circ\pi$ 是李群态射，其切映射消灭 $\mathfrak h$，故诱导连续线性映射 $A:\mathfrak q\to L(G')$。由指数的自然性，靠近单位时 $\theta(\exp(x)H)=\exp_{G'}(A\bar x)$，所以 $\theta$ 解析；反向由 $\pi$ 的解析性立即得出。任何满足该泛性质的两个结构，先以恒等映射得各自的 $\pi$ 为态射，再以另一结构为目标，便知两方向的恒等映射皆为态射。这证明唯一性。

---
