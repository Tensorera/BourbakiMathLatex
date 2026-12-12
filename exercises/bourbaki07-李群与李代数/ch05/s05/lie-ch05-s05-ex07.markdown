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

a) 正则局部环是析因环，故高度一素理想 \(\mathfrak p\) 为主理想，在 \(\mathfrak m/\mathfrak m^2\) 的像维数至多 \(1\)。惯性条件给 \(s(x)-x\in\mathfrak p\)，故 \(\varepsilon(s)-1\) 的秩至多 \(1\)。若像为非单位元即为伪反射；若“伪反射”按 §2 排除单位元，则题面必须同时允许 \(\varepsilon(s)=1\)（例如 \(s=1\)）。

b) 令 \(H\) 为 \(\varepsilon(G)\) 中由伪反射生成的正规子群在 \(G\) 中的逆像，故含 \(\ker\varepsilon\)。对每个 \(R'\) 的高度一素理想上方的素理想，\(R/R'\) 的惯性群由 a) 包含在 \(H\) 中，因而中间扩张 \(R^H/R'\) 在这些高度一处不分歧（惯性群在商 \(G/H\) 中的像平凡）。\(R^H\) 整闭，因为 \(R\) 整闭且取有限群不变量保持整闭。它在 \(R'\) 上有限（为有限模 \(R\) 的子模），且分式域扩张可分。若 \(R'\) 正则，由分歧纯性，有限映射 \(R'\to R^H\) 是 étale。中间不变量环是局部环（不在 \(\mathfrak m\) 内的元素的逆仍不变），且由 (ii) 它的剩余域仍是 \(k\)。故该有限 étale 代数在闭点的纤维仅为 \(k\)，局部基上的秩为 \(1\)。于是 \(R^H=R'\)；用分式域的有限群对应得 \(H=G\)，即所求。若仅用原题所说的非单位伪反射的原像生成 \(H\)，在有野惯性的情形不能先假定它含 \(\ker\varepsilon\)，所以这里取上述逆像。

c) 由 (ii) \(G\) 在 \(k\) 上平凡作用。\(\operatorname{gr}R=S_k(V)\)，故若 \(\varepsilon(s)=1\)，\(s\) 在每个分次分量上恒等。若 \(d=s(a)-a\ne0\)，取其有限的 \(\mathfrak m\)-阶 \(j\)（由 Krull 交定理），则 \(s^i(d)\equiv d\bmod\mathfrak m^{j+1}\)。设 \(m=\operatorname{ord}(s)\)，将这些差求和得 \(0=s^m(a)-a\equiv md\bmod\mathfrak m^{j+1}\)，而 \(m\) 在 \(k\) 中非零，矛盾。故 \(\varepsilon\) 忠实。

诱导滤链的定义直接给相伴分次的单射。若某个齐次类为 \(G\)-不变量，从 \(\mathfrak m^n\) 任取代表 \(a\)，对之取 \(|G|^{-1}\sum_g g(a)\)，得到 \(R'\cap\mathfrak m^n\) 中同一分次类的代表。故像恰是分次不变量。

d) 令 \(I=(x_1,\ldots,x_l)\subset R'\)。任给 \(y\in\mathfrak m'\)，其首个非零分次类可写成 \(\sum P_i \overline b_i\)，系数按次数选取。按 c) 提升各系数，减去 \(\sum x_i b_i\) 后提高诱导滤链的阶数。有限次迭代给 \(y\in I+\mathfrak m'_N\) 对任意 \(N\) 成立。又有限整扩张的唯一闭点在 \(\mathfrak m'\) 上方，故 \(\sqrt{\mathfrak m'R}=\mathfrak m\)，从而某个 \(d\) 有 \(\mathfrak m^d\subset\mathfrak m'R\)。于是
\[
R'\cap\mathfrak m^{dN}\subset R'\cap(\mathfrak m')^NR=(\mathfrak m')^N.
\]
末等号由对 \(R\) 的 Reynolds 投影（它是 \(R'\)-线性的）得到。在 \(R'/I\) 上用 Krull 交定理可得 \(y\in I\)。所以这些元素生成 \(\mathfrak m'\)。整扩张使 \(\dim R'=\dim R=l\)，从而极大理想由至多 \(l\) 元生成，\(R'\) 正则。

---
