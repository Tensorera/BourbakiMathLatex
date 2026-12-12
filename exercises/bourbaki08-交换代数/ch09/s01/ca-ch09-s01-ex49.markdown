## 题面

**第 49 题**

设 A 是一个环，E 是一个有限生成投射 A -模，且 $u \in \text{End}_{\mathbf{A}}(\mathbf{E})$。若 E 是自由 A -模，我们用 $\det_{\mathbf{E}}(u)$ 表示 $u$ 的行列式。一般地，可以选取一个 A -模 F 使得 $\mathbf{E} \oplus \mathbf{F}$ 是一个有限生成自由 A -模，我们令

$$
\det _ {E} (u) = \det _ {E \oplus F} (u \oplus 1 _ {F}).
$$

**a)** 证明 $\operatorname{det}_{\mathbf{E}}(u)$ 与 F 的选取无关，$\operatorname{det}_{\mathbf{E}}(1_{\mathbf{E}}) = 1$，且有 $\operatorname{det}_{\mathbf{E}}(u \circ v) = \operatorname{det}_{\mathbf{E}}(u) \cdot \operatorname{det}_{\mathbf{E}}(v)$（对任意 $u, v$，在 $\operatorname{End}_{\mathbf{A}}(\mathbf{E})$ 中）。

**b)** 设 L 是 E 的一个在 $u$ 下稳定的直和项子模，并用 $u_{\mathrm{L}} \in \mathrm{End}_{\mathrm{A}}(\mathrm{L})$ 与 $u_{\mathrm{E/L}} \in \mathrm{End}_{\mathrm{A}}(\mathrm{E/L})$ 表示由 $u$ 定义的自同态。则有 $\det_{\mathrm{E}}(u) = \det_{\mathrm{L}}(u_{\mathrm{L}}) \cdot \det_{\mathrm{E/L}}(u_{\mathrm{E/L}})$。令 T 为未定元，E[T] = A[T] $\otimes_{\mathrm{A}}$ E，并把 $u$ 等同于 $1_{\mathrm{A[T]}} \otimes_{\mathrm{A}} u \in \mathrm{End}_{\mathrm{A[T]}}(\mathrm{E[T]})$。令

$$
\chi_ {\mathrm{E}} (u) = \det (\mathrm{T}. 1 - u)
$$

（$u$ 的特征多项式）以及

$$
\overline {{{{\chi}}}} _ {\mathrm{E}} (u) = \det (1 + u \mathrm{T}) = \sum_ {n \geqslant 0} \operatorname{Tr} \left(\Lambda ^ {n} (u)\right) \mathrm{T} ^ {n}
$$

其中 1 表示 $1_{\mathrm{E[T]}}$（参见 A, III, 第 107 页）。

**c)** 我们有 $\overline{\chi}_{\mathrm{E}}(0) = 1$。设 E 是常秩 $r$ 的局部自由模。我们有 $\overline{\chi}_{\mathrm{E}}(1_{\mathrm{E}}) = (1 + \mathrm{T})^{r}$。若 $\sigma_r: \mathrm{A}[\mathrm{T}, \mathrm{T}^{-1}] \to \mathrm{A}[\mathrm{T}, \mathrm{T}^{-1}]$ 表示映射 $(\sigma_r f)(\mathrm{T}) = \mathrm{T}^r. f((- \mathrm{T})^{-1})$，则有 $\sigma_r(\sigma_r(f)) = (-1)^r f$ 及 $\sigma_r(\overline{\chi}_{\mathrm{E}}(u)) = \chi_{\mathrm{E}}(u)$。

**d)** 设 $\alpha: \mathrm{A} \to \mathrm{A}'$ 是环同态。我们有 $\overline{\chi}_{\mathrm{A}'\otimes_{\mathrm{A}}\mathrm{E}}(\mathrm{Id}_{\mathrm{A}'} \otimes_{\mathrm{A}} u) = \alpha(\overline{\chi}_{\mathrm{E}}(u))$，其中我们把由 $\alpha$ 定义的同态 $\mathrm{A}[\mathrm{T}] \to \mathrm{A}'[\mathrm{T}]$ 仍记作 $\alpha$。

**e)** 我们有 $\overline{\chi}_{\mathrm{E}}(u) \in \Lambda(\mathrm{A})$。对每个 $n \in \mathbf{J}$，有

$$
\begin{array}{l} \lambda_ {n} ^ {\mathrm{A}} (\overline {{\chi}} _ {\mathrm{E}} (u)) = \overline {{\chi}} _ {\Lambda^ {n} (\mathrm{E})} (\Lambda^ {n} (u)), \\ \psi_ {n} ^ {\mathrm{A}} (\overline {{\chi}} _ {\mathrm{E}} (u)) = \overline {{\chi}} _ {\mathrm{E}} (u ^ {n}). \end{array}
$$

（只需在 A 的谱上局部地验证这些公式，因而可设 E 等于 $\mathbf{A}^r$。设 $(u_{ij})_{1\leqslant i,j\leqslant r}$ 是 $u$ 的矩阵，$(\mathrm{X}_{ij})_{1\leqslant i,j\leqslant r}$ 是一族未定元，令 $\mathbf{B} = \mathbf{Z}[(\mathrm{X}_{ij})]$，并设 $v$ 是 $\mathbf{B}^r$ 的以 $\mathrm{X} = (\mathrm{X}_{ij})_{1\leqslant i,j\leqslant r}$ 为矩阵的自同态。只需对 $\mathbf{B}^r$ 与 $v\in \operatorname {End}_{\mathbf{B}}(\mathbf{B}^r)$ 验证这些公式。可以把 B 嵌入一个代数闭域 C，于是只需对 $\mathbf{C}^r$ 与 $w = \operatorname {Id}_{\mathbf{C}}\otimes_{\mathbf{B}}v$ 验证这些公式。设 $a_1,\dots,a_r$ 是 $w$ 的特征值，于是 $\overline{\chi}_{\mathbf{C}^r}(w) = \prod_i(1 + a_i\mathrm{T})$。我们有 $\psi_n^{\mathrm{C}}(\overline{\chi}_{\mathbf{C}^r}(w)) = \prod_{i = 1}^{r}(1 + a_i^n\mathrm{T}) = \overline{\chi}_{\mathbf{C}^r}(w^n)$。此外 $\chi_{\Lambda^n (\mathbf{C}^r)}(\Lambda^n (w)) = \prod_{\mathrm{H}}(1 + a_{\mathrm{H}}\mathrm{T})$，其中 H 取遍由 $n$ 个元素组成的 $\{1,\dots,r\}$ 的子集所成的集合，且 $a_{\mathrm{H}} = \prod_{h\in \mathrm{H}}a_h$。现在可以应用第 59 页习题 46 $d)$，得出 $\lambda_n^{\mathrm{C}}(\overline{\chi}_{\mathbf{C}^r}(w)) = \overline{\chi}_{\Lambda^{n}(\mathbf{C}^{r})}(\Lambda^{n}(w)).$

$$
- \mathrm{T} \left[ \frac {d}{d \mathrm{T}} \overline {{{\chi}}} _ {\mathrm{E}} (u) \right] / \overline {{{\chi}}} _ {\mathrm{E}} (u) = \sum_ {n \in \mathbf {J}} \operatorname{Tr} (u ^ {n}) (- \mathrm{T}) ^ {n},
$$

换言之，$\mathrm{L}_n(\overline{\chi}_{\mathrm{E}}(u)) = \mathrm{Tr}(u^n)$ 对 $n \in \mathbf{J}$ 成立。（推理与 $e$ ) 中的类似。）

**g)** 设 E' 是有限生成投射 A-模，且 $u' \in \mathrm{End}_{\mathbf{A}}(\mathbf{E}')$。在环 $\Lambda(\mathbf{A})$ 中，

$$
\overline {{{{\chi}}}} _ {\mathrm{E} \otimes_ {\mathrm{A}} \mathrm{E} ^ {\prime}} (u \otimes_ {\mathrm{A}} u ^ {\prime}) = \overline {{{{\chi}}}} _ {\mathrm{E}} (u) * \overline {{{{\chi}}}} _ {\mathrm{E} ^ {\prime}} (u ^ {\prime}).
$$

（推理与 e) 中的类似。）

$h$ ) 设 $k$ 是特征 $p\ne0$ 的代数闭域，E 是 $k$ 上有限维 $n$ 的向量空间，$u$ 是 E 的自同态。我们用 $\tilde{\chi}_{\mathrm{E}}(u)$ 表示 $\overline{\chi}_{\mathrm{E}}(u)$ 经典范同态（第 57 页习题 43 及第 53 页习题 39）在 $\mathbf{W}(k)$ 中的像：

$$
\Lambda (k) \xrightarrow {\mathrm{E} ^ {- 1}} \mathrm{U} (k) \longrightarrow \mathrm{U} _ {p ^ {\infty}} (k) \longrightarrow \mathrm{W} (k).
$$

证明：若 $\alpha_{1},\ldots,\alpha_{n}$ 是自同态 $u$ 的特征值，则有

$$
\tilde {\chi} _ {E} (u) = \sum_ {i = 1} ^ {n} \tau (\alpha_ {i}) \quad \text { in } \quad W (k).
$$

## 解答

**a)** 在每个素处局部化，有限投射模 $E,F$ 都自由，$u\oplus1_F$ 的行列式是分块行列式 $\det(u)\det(1_F)=\det(u)$。所以两个补模给出的值局部均相同，进而在 $A$ 中相同。单位与乘法也可在这些局部的普通自由模上检验。

**b)** 选择 $E=L\oplus L'$，则 $L'\simeq E/L$；关于该分解的 $u$ 为分块上三角。局部化后行列式等于两个对角块行列式之积，故全局也成立。自由模上 $\det(1+uT)$ 的第 $n$ 系数是第 $n$ 阶主子式之和，即 $\Lambda^n(u)$ 的迹；逐处核对给题示展开。

**c)** 零自同态时结果为 $1$。恒等自同态时局部为秩 $r$ 的单位矩阵，给 $(1+T)^r$。直接代入有 $T^r(-T^{-1})^r=(-1)^r$，所以 $\sigma_r^2(f)=(-1)^rf$。又在常秩 $r$ 的局部自由表示内，
$T^r\det(1-uT^{-1})=\det(T1-u)$，故 $\sigma_r(\overline\chi_E(u))=\chi_E(u)$。

**d)** 对选定的自由补模，基变换后的补模仍为自由直和中的补模。行列式是矩阵元的整多项式，故与系数同态交换，得式。

**e)、f)、g)** $\det(1+uT)$ 常数项为 $1$。这些恒等式可逐素核对，故可用有限自由模；再把每个矩阵替成独立的整数变量矩阵。泛多项式环单射进其分式域的代数闭包；由 d) 及 $\lambda,\psi,L,*$ 对系数的自然性，可在该域中证明，之后逐项回到泛环再特化。任一矩阵可取上三角形，设其对角元为 $a_i$，另一矩阵的对角元为 $b_j$。于是 $\overline\chi_E(u)=\prod_i(1+a_iT)$。$\Lambda^n(u)$ 的对角元为各 $\prod_{i\in H}a_i$（$|H|=n$），$u^n$ 的对角元为 $a_i^n$，张量矩阵的对角元为 $a_i b_j$。习题 46(d) 的外幂与乘法公式以及习题 48 的 $\psi_n=F_n$、$F_n(1+a_iT)=1+a_i^nT$，分别给 e)、g)。而 $L_n$ 把该乘积变为 $\sum_i a_i^n=\operatorname{Tr}(u^n)$，即原文在 e)、g) 之间未标号的 f)。

**h)** 代数闭域上同样有 $\overline\chi_E(u)=\prod_i(1+\alpha_iT)$。$E^{-1}$ 把普通乘积送到 Witt 加法，且把 $1+\alpha_iT$ 送到 $\tau(\alpha_i)$。投影到 $p$ 幂坐标仍是环同态，并保这些 Teichmüller 元，故得到所示和。

---
