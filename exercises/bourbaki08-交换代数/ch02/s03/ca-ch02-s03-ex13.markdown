## 题面

**第 13 题** ¶

设 G 是一个有限群，其阶 n 是一个素数 p 的幂 $p^{f}$ ，而 K 是特征为 p 的域。

**(a)** 设 E 是一个 G 在其上作用的有限集（《代数》第 I 章 § 7 第 2 节）；若 $E'$ 是 E 中对所有 $g \in G$ 都不变的元素组成的集合，证明 $\text{Card}(E) \equiv \text{Card}(E') \pmod{p}$ 。由此推出：若 G 不化为它的单位元 e，则 G 的中心 Z 不化为 e（让 G 通过内自同构作用在它自身上）。断言 G 是可解的（《代数》第 I 章 § 6 习题 14）。

**(b)** 设 V 是 K 上的一个向量空间，$\rho$ 是 G 到 $\mathbf{GL}(V)$ 的一个同态。设 $V'$ 是 $x \in V$ 中在线性映射 $\rho(g)$ （其中 $g \in G$ ）下不变的元素组成的集合。证明：若 $V'$ 化为 0，则 V 必化为 0。（若 $x \in V$ 且 $x \neq 0$ ，对由诸元素 $\rho(g).x$ （其中 $g \in G$ ）生成的 V 的加法子群 E 应用 (a)。）

**(c)** 设 $\mathbf{A} = \mathbf{K}^{(\mathbf{G})}$ 是群 $\mathbf{G}$ 在 $\mathbf{K}$ 上的代数（《代数》第 III 章 § 1），$\mathbf{I}$ 是 $\mathbf{A}$ 的（ $\mathbf{K}$ 上的）由诸元素 $1 - g$ （其中 $g \in \mathbf{G}$ ）生成的向量子空间。证明 $\mathbf{I}$ 是 $\mathbf{A}$ 的 Jacobson 根，且 $\mathbf{A} / \mathbf{I}$ 同构于 $\mathbf{K}$ （利用 (b) 及 Jacobson 根的定义）；由此推出 $\mathbf{I}$ 是幂零的。

**(d)** 设 V 是一个有限生成 A-模，V′ 是 V 中对所有 $g \in G$ 满足 g.x = x 的元素 x 组成的集合。证明下列不等式成立

$$
(*) \dim_ {\mathbb {K}} (\mathrm{V}) \leqslant n. \dim_ {\mathbb {K}} (\mathrm{V} / \mathrm{IV}); \quad (* *) \dim_ {\mathbb {K}} (\mathrm{V}) \leqslant n. \dim_ {\mathbb {K}} (\mathrm{V} ^ {\prime}).
$$

（为建立 (*)，利用命题 4 的推论 2；通过考虑 V 在 K 上的对偶向量空间推出 (**)。）为使不等式 (*) （相应地 (**)）两边相等，必须且只需 V 是自由 A-模（参看命题 5 的推论 1）。

## 解答

---
