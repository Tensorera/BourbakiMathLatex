## 题面

**第 5 题**

用 H(G) 表示分次 R-代数 H(Ω(G))（参见~习题 4）。

$a$ ) 空间 $\mathrm{H}^p (\mathbf{G})$ 当 $p > n$ 时为零，当 $p = n$ 与 $p = 0$ 时维数为 1。空间 $\mathrm{H}^1 (\mathrm{G})$ 可典则地与 $\mathfrak{c}^*$ 等同，其中 $\mathfrak{c} = \mathrm{L}(\mathrm{C}(\mathrm{G}))$。

**b)** 以下假定 G 是半单的。证明 $\mathrm{H}^{1}(\mathrm{G})=\mathrm{H}^{2}(\mathrm{G})=0$（参见~第 I 章，§6，习题 1）。

**c)** 用 $\mathrm{B}(\mathfrak{g})$ 表示 $\mathfrak{g}$ 上 G-不变的对称双线性型组成的空间；对 $b \in \mathrm{B}(\mathfrak{g})$ 与 $x, y, z$（属于 $\mathfrak{g}$），置 $\tilde{b}(x, y, z) = b([x, y], z)$。证明映射 $b \mapsto \tilde{b}$ 定义了从 $\mathrm{B}(\mathfrak{g})$ 到 $\mathrm{H}^{3}(\mathrm{G})$ 的一个同构（设 $\omega\in\mathrm{H}^{3}(\mathrm{G})$；证明对所有 $x\in g$，存在 g 上唯一的线性形式 $f(x)$ 使 $df(x)=i(x)\omega$，并考察形式 $(x,y)\mapsto-\langle y,f(x)\rangle$）。

$d$) 证明 $\mathbf{R}$-向量空间 $\mathrm{H}^3 (\mathrm{G})$ 的维数等于 $\mathfrak{g}$ 的单理想的个数。

## 解答

**a)** 由习题 4 e)，取单位元处的值可将 $H^p(G)$ 典则等同于 $(\Lambda^p\mathfrak g^*)^G$。零次和顶次的维数为 $1$，因为 $\operatorname{Ad}(G)$ 连通，故其在顶次外积上的行列式为 $1$；超过 $\dim G$ 的外积则为零。一形式不变恰当它在 $[\mathfrak g,\mathfrak g]$ 上为零。限制到典则直和 $\mathfrak g=\mathfrak c\oplus[\mathfrak g,\mathfrak g]$ 的第一项给出 $H^1(G)\simeq\mathfrak c^*$。

**b)** 半单时由 a) 得 $H^1(G)=0$。取正定不变内积，把不变二形式写为 $(Ax,y)$。$A$ 是与伴随表示交换的反对称算子。不同单理想是互不同构的伴随 $G$-模（一个理想上的作用在其他理想上平凡），且各单理想复化仍为单李代数，故 Schur 引理使 $A$ 在每个实单理想上为实标量，反对称性使它为零。因此 $H^2(G)=0$。

**c)** 不变对称形式 $b$ 使 $b([x,y],z)$ 交错并不变，故给出所需上同调类。反过来，令 $\omega\in(\Lambda^3\mathfrak g^*)^G$。由习题 4 e) 它闭，Cartan 公式给 $d(i(x)\omega)=0$。左不变复形计算 $H^2(G)$，故由 b) 可唯一地取线性形式 $f(x)$ 使 $df(x)=i(x)\omega$，唯一性来自 $H^1(G)=0$（零次左不变形式的微分为零）。由唯一性，$f$ 线性且与 $G$ 作用相容。置 $b(x,y)=-f(x)(y)$，则 $b$ 双线性且不变，其反对称部分是 b) 中已证明为零的不变二形式，所以 $b$ 对称。又
$$
\omega(x,y,z)=df(x)(y,z)=-f(x)([y,z])
=b(x,[y,z])=b([x,y],z).
$$
这给出满射。因 $[\mathfrak g,\mathfrak g]=\mathfrak g$，若 $\tilde b=0$ 则 $b=0$，所以也是单射。

**d)** 仍在半单假设下，用正定不变内积将 $\mathrm{B}(\mathfrak g)$ 等同于自伴随的 $G$-等变算子。按 b) 的同一 Schur 论证，这些算子恰是每个单理想上的独立实标量，故维数等于单理想数。

---
