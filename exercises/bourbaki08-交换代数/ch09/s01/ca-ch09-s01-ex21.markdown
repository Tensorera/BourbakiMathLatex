## 题面

**第 21 题**

在习题 1 至 27 中，p 表示一个固定的素数。若 A 是一个环，则维特向量环 W(A) 指的是依附于素数 p 的那个维特向量环。

我们保留前两个习题的假设与记号。

**a)** 乘以 $p$ 在 $\mathbf{W}(\mathbf{K}) / p\mathbf{W}(\mathbf{K})$ 中是单射。

**b)** 设 $\pmb{a}$ 是 $\mathbf{W}(\Omega)$ 中满足 $\pmb{a} \notin \mathbf{W}(\mathbf{K})$ 且 $\wp \pmb{a} \in \mathbf{W}(\mathbf{K})$ 的元素。我们以 $\mathrm{K}(\pmb{a})$ 表示 $\Omega$ 的在 $\mathbf{K}$ 上由分量 $(a_n)_{n \in \mathbb{N}}$（$\pmb{a}$ 的分量）生成的子域。证明 $\mathrm{K}(\pmb{a})$ 是 $\mathbf{K}$ 的交换扩张，其伽罗瓦群同构于拓扑群 $\mathbf{Z}_p$。

**c)** 若 A 是 W(K) 的一个子集，则以 K( $\wp^{-1}(A)$ ) 表示 Ω 的由诸域 K(a)（其中 a 取遍 W(Ω) 中满足 $\wp a \in A$ 的元素）生成的子扩张。在此情形下证明与习题 19, c) 的断言 (i) 至 (iv) 类似的断言。

$d$ ) 设 $\Gamma$ 是 $\Omega$ 在 K 上的自同构群。设 $n$ 是一个 $\geqslant 1$ 的整数，$\varphi_{n}$ 是 $\Gamma$ 到 $\mathbf{Z} / p^{n}\mathbf{Z}$ 中的连续同态。证明存在连续同态 $\varphi$（$\Gamma$ 到 $\mathbf{Z}_{p}$ 中的连续同态），它通过过渡到商诱导出 $\varphi_{n}$。若以 $\mathrm{Hom}_c(\Gamma, \Gamma')$ 表示 $\Gamma$ 到 $\Gamma'$（$\Gamma'$ 为拓扑群）中的连续同态所成的群，证明典范映射

$$
\operatorname{Hom} _ {c} (\Gamma , \mathbf {Z} _ {p}) \otimes_ {\mathbf {Z} _ {p}} (\mathbf {Q} _ {p} / \mathbf {Z} _ {p}) \rightarrow \operatorname{Hom} _ {c} (\Gamma , \mathbf {Q} _ {p} / \mathbf {Z} _ {p})
$$

是同构。

## 解答

设 $\Gamma$ 为 K 的绝对 Galois 群（与代数闭包的自同构群等同）。本题的商应为 $C=W(K)/\wp W(K)$；按 a) 写作 $W(K)/pW(K)$ 时乘 $p$ 恒为零，且例如 $K=\mathbf F_p$ 时该商非零。

先说明 $C$ 规范同构于 $\varprojlim W_n(K)/\wp W_n(K)$。一组相容类的代表可逐次调整：两代表的截断差是某个 $\wp z$，把 $z$ 提升到下一层后减去其 $\wp$ 即可。如果一个 Witt 向量在各层都等于 $\wp$ 的像，可逐次选相容原像：任意高一层解的截断和已选低层解只差一个常数 Witt 向量，而常数截断满射，所以可调整。由习题 19(ii)，取这些相容的有限层配对得到
$$
C\simeq \operatorname{Hom}_c(\Gamma,\mathbf Z_p).
$$
每个 $a\in W(K)$ 的方程 $\wp x=a$ 在可分闭包中可逐坐标解。以上配对也可直接写成 $\sigma x-x$。

**a)** 修正后的 $C$ 中，乘 $p$ 单射，因为右边的靶 $\mathbf Z_p$ 无 $p$-挠。

**b)** 每项坐标解可分代数。各共轭解相差固定的常数 Witt 向量，故生成域 $K(x)$ 是 Galois；其固定群是相应特征的核。若 $x\notin W(K)$，此特征非零，紧致性使其像是 $\mathbf Z_p$ 的非零闭子群，必为某个 $p^r\mathbf Z_p$，拓扑同构于 $\mathbf Z_p$。

**c)** 对任意 Galois 扩张 $L/K$，双线性配对由 $\sigma x-x$ 给出，换代表无影响。像均连续；因上述有限层同构相容，任一 $\operatorname{Gal}(L/K)\to\mathbf Z_p$ 的连续特征拉回于 $\Gamma$ 后有 Witt 代表，且解的坐标域被原核固定，故该配对把在 $L$ 中可解的类识别为连续特征群。

子群—扩张的准确类比需要在 $C$ 中取闭且 $p$ 饱和的 $\mathbf Z_p$-子模 $D$（闭是对 $p$ 进拓扑，饱和指 $p\chi\in D$ 蕴涵 $\chi\in D$）。在扩张侧取若干 $\mathbf Z_p$-扩张的合成，也就是被到 $\mathbf Z_p$ 的连续特征分离的 Galois 商。未加饱和性无法得到双射：$\chi$ 和 $p\chi$ 生成相同的坐标域。由每个 $a$ 对应特征的核可知，任意集给出的扩张均为所说的合成。一个固定群的零化子显然闭且饱和。

为证反过来，有限层配对给 $C/p^mC\simeq\operatorname{Hom}_c(\Gamma,\mathbf Z/p^m)$：左边由前述截断计算，参见习题 20。若 $\chi\notin D$，先取 $n$ 使 $\chi\notin D+p^n C$。对任意 $m\ge n$，饱和性给 $p^{m-n}\chi\notin D+p^mC$。有限层对偶遂给某 $\gamma_m$ 使所有 $D$ 中特征在其上取值属于 $p^m\mathbf Z_p$，而 $\chi(\gamma_m)\notin p^n\mathbf Z_p$。这些条件各为闭，随 $m$ 递减，由紧致性得满足全部条件的 $\gamma$，从而证明双零化子。评价把相应的 Galois 群同胚到 $\operatorname{Hom}_{\mathbf Z_p}(D,\mathbf Z_p)$（逐点收敛）：任一线性泛函模 $p^m$ 由 $D/p^mD$ 因子分解，饱和性使它嵌入 $C/p^m C$；用有限层对偶的延拓，再用紧致性同时实现所有 $m$ 的评价。评价连续，且源紧、靶 Hausdorff。

**d)** $\varphi_n$ 对应一个第 $n$ 层的 Witt 类。取其代表，再延长为无限 Witt 向量，就由上述配对得到提升 $\varphi$。核恰为 $p^n\operatorname{Hom}_c(\Gamma,\mathbf Z_p)$（一项取值皆在 $p^n\mathbf Z_p$ 时可连续地除 $p^n$）。所以模 $p^n$ 得有限层的同构。当把 $\mathbf Z/p^n$ 嵌入 $\mathbf Q_p/\mathbf Z_p$ 时，过渡映射乘 $p$；这也是张量层的过渡。任何到离散靶 $\mathbf Q_p/\mathbf Z_p$ 的连续特征像有限，故取归纳极限正得到题给的张量同构。

---
