## 题面

设 B 是一个 k-双代数（III，第 148 页），我们经由余单位 $\beta: \mathbf{B} \to k$ 将其视为一个增广 k-代数（X，第 196 页，习题 27）；我们假设 $k$ -模 B 是投射的。

a) 设 M、N 为两个左 B-模。习题 7 中的同态 ∨ 等同于一个次数为零的分次同态

$$
\mathrm{H} ^ {\bullet} (\mathbf {B}, \gamma ; \mathbf {M}) \otimes_ {k} \mathrm{H} ^ {\bullet} (\mathbf {B}, \gamma ; \mathbf {N}) \rightarrow \mathrm{H} ^ {\bullet} (\mathbf {B} \otimes_ {k} \mathbf {B}, \gamma \otimes \gamma ; \mathbf {M} \otimes_ {k} \mathbf {N});
$$

通过与由余乘法诱导的同态复合，由此推出一个次数为零的分次同态 $\cup: H'(B, \gamma; M) \otimes_k H'(B, \gamma; N) \to H'(B, \gamma; M \otimes_k N)$ 。

b) 设 C 为结合含幺 k-代数，我们赋予其由 γ 导出的 B-模结构。证明同态 ∪ 在 H'(B, γ ; C) 上定义了结合含幺分次 k-代数的结构；若 C 交换且双代数 B 余交换，则代数 H'(B, γ ; C) 是反交换的。

c) 我们取 C = k。证明乘积 ∪ 与 $\operatorname{Ext}_{\mathbf{B}}(k, k)$ 上的复合乘积一致。d) 设 G 是一个群，M 和 N 是两个 $\mathbf{Z}^{(\mathbf{G})}$ -模。我们赋予 M ⊗\_z N 一个 $\mathbf{Z}^{(\mathbf{G})}$ -模结构，它由 $g(x \otimes y) = gx \otimes gy$ （$g \in G$ ， $x \in M$ ， $y \in N$ ）所定义。证明映射

$$
\cup : \mathrm{H} ^ {\bullet} (\mathrm{G}, \mathrm{M}) \otimes_ {\mathbf {z}} \mathrm{H} ^ {\bullet} (\mathrm{G}, \mathrm{N}) \rightarrow \mathrm{H} ^ {\bullet} (\mathrm{G}, \mathrm{M} \otimes_ {\mathbf {z}} \mathrm{N})
$$

是由次数为零的分次同态在同调上诱导的同态

$$
u: \mathrm{C} ^ {*} (\mathrm{G}, \mathrm{M}) \otimes_ {\mathbf {z}} \mathrm{C} ^ {*} (\mathrm{G}, \mathrm{N}) \rightarrow \mathrm{C} ^ {*} (\mathrm{G}, \mathrm{M} \otimes_ {\mathbf {z}} \mathrm{N})
$$

这个同态由 $u(f \otimes h)(g_1, \ldots, g_{p+q}) = f(g_1, \ldots, g_p) \otimes g_1 \ldots g_p h(g_{p+1}, \ldots, g_{p+q})$ 定义，其中

$$
f \in \mathbf {C} ^ {p} (\mathbf {G}, \mathbf {M}), \quad h \in \mathbf {C} ^ {q} (\mathbf {G}, \mathbf {N}), \quad g _ {1} \dots g _ {p + q} \in \mathbf {G}.
$$

（利用第 185 页习题 5。）

## 解答

**a)** $H^\bullet(B,\gamma;M)=\operatorname{Ext}_B^\bullet(k,M)$。$k\otimes_k k=k$ 且无正次 Tor，故习题 7 b) 给出题示外积。沿余乘法 $c:B\to B\otimes B$ 限制扩张或复形得到到系数 $M\otimes N$ 的上同调映射，其中 $B$ 作用为对角作用。复合即杯积。

**b)** 也可取 $k$ 的投射分解 $P$，选择 $B$-线性的对角提升 $D:P\to P\otimes_k P$；靶用 $c$ 的作用，增广到 $k$，其正合性来自 $P$ 是 $k$ 上逐项投射的分解。任何这样的提升同伦唯一。两种三重对角的复合都提升同一映射，因为余乘法结合，故同伦；结合 $C$ 的乘法得到杯积结合律。余单位保证单位上链 $k\to C$ 与任一上链相乘给原类。若 $c$ 余交换，分次交换 $P\otimes P\to P\otimes P$ 也是 $B$-线性的，与 $D$ 复合后仍为同一增广的提升，故同伦。若 $C$ 也交换，则得 $a\cup b=(-1)^{pq}b\cup a$。

**c)** 在系数为 $k$ 时，用分解间的分次链映射表示 $a,b$。外积是分别作用在两因子，随后沿 $D$ 拉回。先在第二因子施表示 $b$ 的映射、在第一因子保持分解，再经 $P\otimes k\simeq P$，就给出 $b$ 的一个链提升，因为应用 $k$ 的增广后所得仍表示 $b$（余单位使该比较同伦于恒等）。接着施表示 $a$ 的上链，得到 $a\circ b$。这正是外积后拉回的链公式，故杯积和 Ext 复合相同。

**d)** 群的非齐次 bar 分解有对角近似
$$
D[g_1|\cdots|g_n]
=\sum_{p=0}^n[g_1|\cdots|g_p]\otimes
(g_1\cdots g_p)[g_{p+1}|\cdots|g_n].
$$
按对角作用延拓为群环线性。它在零度提升 $1\mapsto1\otimes1$；代入 bar 面映射，内部面分别落在截断的左、右段，端点项在相邻截断间相消，故为链映射。由比较的唯一性可用它计算杯积。对度 $p,q$ 的上链，只有截断在 $p$ 的项留下，求值恰是题给 $f(g_1,\ldots,g_p)\otimes(g_1\cdots g_p)h(g_{p+1},\ldots,g_{p+q})$。

---
