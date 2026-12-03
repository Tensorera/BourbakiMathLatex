## 题面

**第 7 题** ¶

\*设 R 是一个正则局部环（Commutative Algebra, Chap. VIII, §5, no. 1），其极大理想为 m，剩余域为 k。设 G 是 R 的一个有限自同构群，$R' = R^{G}$ 是 R 中由在 G 下不变的元素组成的子环。这是一个局部环，其极大理想为 $m' = m \cap R'$。假设：

**(i)** $R'$ 是诺特的，且 R 是一个有限型 $R'$-模。

**(ii)** 复合映射 $R'\to R\to k$ 是满射。

置 $V = \mathfrak{m} / \mathfrak{m}^2$；这是一个 $k$-向量空间。$G$ 在 $R$ 上的作用定义了一个同态 $\varepsilon : G \to \mathbf{GL}(V)$。

**a)** 设 $\mathfrak{p}$ 是 $R$ 的一个高度为 1 的素理想（Commutative Algebra, Chap. VII, §1, no. 6），$s \in G$ 满足 $s(\mathfrak{p}) = \mathfrak{p}$ 且 $s$ 平凡地作用在 $R / \mathfrak{p}$ 上。证明 $\varepsilon(s)$ 是 $V$ 的一个伪反射。（注意 $\mathfrak{p}$ 在 $\mathfrak{m} / \mathfrak{m}^2$ 中的像的维数是 0 或 1。）

**b)** 证明：若 $R'$ 正则，则子群 $\varepsilon(G)$（$\mathbf{GL}(V)$ 的子群）由伪反射生成。（设 H 是 G 中由其在 $\varepsilon$ 下的像为伪反射的元素生成的子群，$R^{H}$ 是 R 中由在 H 下不变的元素组成的子环。利用 a) 证明：$R'$ 的任何高度为 1 的素理想都不在 $R^{H}$ 中分歧；利用 $R^{H}$ 是整闭的这一事实，借助纯性定理 $^{11}$ 推出 $R' = R^{H}$，从而 H = G。）

**c)** 现在设 $\mathbf{G}$ 的阶与 $k$ 的特征互素。证明 $\varepsilon$ 是单射。

设 $(\mathfrak{m}_{n}^{\prime})$ 是 $R^{\prime}$ 的、由 R 的 m-进滤链 $(\mathfrak{m}^{n})$ 诱导的滤链，并设

$$
i: \mathrm{gr} (\mathrm{R} ^ {\prime}) \to \mathrm{gr} (\mathrm{R})
$$

是从 $R'$ 的相伴分次代数到 R 的相伴分次代数的典范同态（Commutative Algebra, Chap. III, §2）。证明 i 是单射，且它的像是子环 $\mathrm{gr}(R)^{\mathrm{G}}$，即 $\mathrm{gr}(R)$ 中由在 G 下不变的元素组成的子环。

$d)$ 沿用 $c$ ) 的假设与记号，并进一步假设 $\varepsilon (\mathbf{G})$ 由伪反射生成。若 $l = \dim V$，设 $\mathrm{P}_1,\ldots ,\mathrm{P}_l$ 是 $k$-代数 $\mathrm{gr}(R)^{\mathrm{G}}$ 的代数无关的齐次生成元（由 Th. 4 以及 $\mathrm{gr}(R)$ 可与 V 的对称代数等同这一事实，这样的元素存在）；设 $p_1,\ldots ,p_l$ 是它们的次数。由 $c$ )，可以找到 $x_{i}\in \mathfrak{m}_{p_{i}}^{\prime}$ 使得 $\mathrm{gr}(x_i) = \mathrm{P}_i$。证明诸 $x_{i}$ 生成理想 $\mathfrak{m}'$，并由此推出 $R'$ 是正则的。*

## 解答

---
