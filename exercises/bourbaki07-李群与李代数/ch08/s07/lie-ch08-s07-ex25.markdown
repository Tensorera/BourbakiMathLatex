## 题面

**第 25 题** ¶

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

所考察的所有 g-模（习题14和15中的模除外）均假定为有限维的。

令 a 为李代数，U 为其包络代数。将习题24的定义和结果应用于代数 U。特别地，$U' \subset U^*$，且 $U'$ 的对偶可以与代数 $\hat{U} = \varprojlim U/m$ 相识别；典则映射 $U \to \hat{U}$ 是单射（第I章§7的习题3）。

**a)** U 的余代数结构（第II章§1第4节）在对偶 U* 上定义一个代数结构（参见~第II章§1第5节的命题10以及《代数》第III章§11第2节）。若 E、F 是有限维 a-模，

$$
\theta_ {a, b} \circ \theta_ {c, d} = \theta_ {a \otimes c, b \otimes d} \text { for } a \in \mathrm{E}, b \in \mathrm{E} ^ {*}, c \in \mathrm{F}, d \in \mathrm{F} ^ {*}.
$$

推出 $U'$ 是 $U^{*}$ 的子代数。$U'$ 的余代数结构和代数结构使其成为交换双代数（《代数》第III章§11第4节）。

**b)** 令 $x$ 为 $\hat{\mathrm{U}}$ 的一个元素；将 $x$ 与线性形式 $\mathrm{U}' \to k$ 相识别。证明下列性质等价：

**(i)** $x$ 是从 $\mathrm{U}'$ 到 $k$ 的代数同态。

**(ii)** 对所有有限维 a-模 E 和 F，都有 $x_{E \otimes F} = x_{E} \otimes x_{F}$。

（先证明 (ii) 等价于

$$
\left(\mathrm{ii} ^ {\prime}\right) x \left(\theta_ {a \otimes c, b \otimes d}\right) = x \left(\theta_ {a, b}\right) x \left(\theta_ {c, d}\right) \text {if} a \in \mathrm{E}, b \in \mathrm{E} ^ {*}, c \in \mathrm{F}, d \in \mathrm{F} ^ {*},
$$

并使用 $\theta_{a,b}$ 生成 $\mathrm{U}'$ 这一事实。）

$c)$ 令 $x$ 为满足 $\hat{\mathbf{U}}$ ) 中条件 (i) 和 (ii) 的 $b$ 元素。证明下列条件等价：

**(iii)** $x$ 将 $\mathrm{U}'$ 的单位元映为 $k$ 的单位元。

**(iv)** $x \neq 0.$

**(v)** 若给 $k$ 赋予平凡的 $\mathfrak{a}$-模结构，则有 $x_{k} = \mathrm{Id}$。

**(vi)** 对所有 E，$x_{\mathrm{E}}$ 都是可逆的。

（(iii) $\Longleftrightarrow$ (iv) 的等价性由 $x$ 是代数同态这一事实得到。另一方面，$x_{k} = \lambda \mathrm{Id}$，其中 $\lambda \in k$。利用 $\mathfrak{a}$-同构 $k \otimes \mathrm{E} \to \mathrm{E}$，推出对所有 E 都有 $\lambda x_{\mathrm{E}} = x_{\mathrm{E}}$，特别地，取 $\lambda^2 = \lambda$ 得 $\mathrm{E} = k$。$\lambda = 1$ 的情形对应于 $x \neq 0$，因而 (iv) $\Longleftrightarrow$ (v)，且 (vi) $\Longrightarrow$ (v)。为证明 (v) $\Longrightarrow$ (vi)，证明若 F 是 E 的对偶，则 $^t x_{\mathrm{F}} \circ x_{\mathrm{E}} = \lambda \mathrm{Id}_{\mathrm{E}}$。）

**d)** 令 G 为 $\hat{U}$ 中满足上述条件 (i) 至 (vi) 的元素集。证明 G 是 $\hat{U}$ 的可逆元素群的子群。

令 $x \in G$。若 E 是有限维 $\mathfrak{a}$-模，则 $x_{\mathrm{E}} \in \mathbf{GL}(\mathrm{E})$。特别地，取 $\mathrm{E} = \mathfrak{a}$，赋予其伴随表示；这给出元素 $x_{\mathfrak{a}} \in \mathbf{GL}(\mathfrak{a})$。证明 $x_{\mathfrak{a}}$ 是 $\mathfrak{a}$ 的自同构（使用由括号给出的 $\mathfrak{a}$-同态 $\mathfrak{a} \otimes \mathfrak{a} \to \mathfrak{a}$）。这给出同态 $v: \mathrm{G} \to \operatorname{Aut}(\mathfrak{a})$。若 $\mathrm{E}$ 是有限维 $\mathfrak{a}$-模，

$$
x _ {\mathrm{E}} (y. e) = v (x) (y). x _ {\mathrm{E}} (e) \quad \mathrm{if} y \in \mathfrak {a}, e \in \mathrm{E}
$$

（使用由 $\mathfrak{a}$ 在 $\mathfrak{a} \otimes \mathrm{E} \to \mathrm{E}$ 上的作用给出的 $\mathfrak{a}$-同态 $\mathrm{E}$。）

**e)** U 的主反自同构 $\sigma$ 由连续性延拓到 $\hat{\mathbf{U}}$。其转置保持 $\mathrm{U}'$ 稳定，并在 $\mathrm{U}'$ 上诱导逆（《代数》第III章§11习题4）。若 $x \in \mathrm{G}$，则 $\sigma(x) = x^{-1}$。

$f$ ) 假设 $\mathfrak{a}$ 是半单的 $^{16}$。令 $n$ 为 $\mathfrak{a}$ 的幂零元。则存在唯一的 $e^n$ 中的元素 $\mathrm{G}$，使得对每个有限维 $(e^n)_{\mathrm{E}} = \exp (n_{\mathrm{E}})$-模 E 都有 $\mathfrak{a}$。有 $v(e^n) = \exp (\operatorname {ad}n)\in \operatorname {Aut}(\mathfrak{a})$，所以 $\operatorname {Aut}_e(\mathfrak{a})\subset v(\mathrm{G})$。

证明若 b 是由幂零元素组成的 a 的子代数，则

$$
e ^ {n}. e ^ {m} = e ^ {\mathrm{H} (n, m)} \quad \text { for } n, m \in \mathfrak {b},
$$

其中 H 表示 Hausdorff 级数（第II章§6）。

## 解答

**a)** 由包络代数的余乘法，$u$ 在 $E\otimes F$ 上按 $\Delta(u)$ 作用，所以张量矩阵系数恰是两个矩阵系数的乘积。它们张成有限对偶，故有限对偶为子代数。余乘法由原乘法转置，双代数相容式由 $\Delta$ 的代数同态性质转置。交换性来自 $\Delta$ 余交换。

**b)** 对所有分解向量和分解线性形式配对，张量作用恒等式等价于矩阵系数上的乘法恒等式。由张成性，这正是乘法性。

**c)** 令 $x_k=\lambda I$，其中 $\lambda$ 也是在有限对偶的单位（包络余单位）上的取值。$k\otimes E\simeq E$ 给 $x_E=\lambda x_E$，故非零等价于 $\lambda=1$。若 $\lambda=1$，对配对 $E^*\otimes E\to k$ 使用自然性，得到 $(x_{E^*})^t x_E=I$，所以每个 $x_E$ 可逆。反过来对平凡模要求可逆即 $\lambda=1$。

**d)** 自然族的逐模乘积和逆仍保张量及单位，故形成群。括号和作用都是模同态，分别应用自然性给出括号的保留及 $x_E(ye)=v(x)(y)x_E(e)$。

**e)** 主反自同构把有限余维双边理想置换，所以作用延拓到逆极限并转置到有限对偶。配对下其在 $E$ 上的作用为 $(x_{E^*})^t$，由 c) 对群元素恰是 $x_E^{-1}$。原包络反自同构的 antipode 等式转置给有限对偶的逆算子等式。

**f)** 幂零元在所有有限维半单 Lie 代数表示中作用幂零（例如嵌入秩一三元组并用权理论）。指数在有限维模上与一切互联算子交换，在张量上分解为两个交换指数的积，故给出群元素。其伴随像为所求，从而含 $\operatorname{Aut}_e$。对由幂零元构成的子代数，在每个有限维模上用 Engel 定理同时严格三角化，指数与 Hausdorff 级数均截断，BCH 恒等式逐模成立。

---
