## 题面

**第 54 题**

设 C 是环，A 是一个 C-代数（不必交换）。我们用 $\mathrm{Rep}_{\mathrm{C}}(\mathbf{A})$ 表示由作为有限生成投射 C-模的 A-模的类所成的加法集，并用 $\bar{\mathrm{R}}_{\mathrm{C}}(\mathring{\mathrm{A}})$ 表示 Grothendieck 群 K( $\mathrm{Rep}_{\mathrm{C}}(\mathbf{A})$ )（参见 A, VIII, § 10, n° 6）。a) 设 $\alpha : \mathrm{A}' \to \mathrm{A}$ 是 C-代数的同态。若 E 是 $\mathrm{Rep}_{\mathrm{C}}(\mathbf{A})$ 型的 A-模，则模 $\alpha_{*}\mathrm{E}$（由 A 到 $\mathrm{A}'$ 的纯量限制得到，A, II, 第 30 页）是 $\mathrm{Rep}_{\mathrm{C}}(\mathrm{A}')$ 型的 A'-模，且 [E] $\mapsto [\alpha_{*}\mathrm{E}]$ 定义了同态 $\alpha_{*}: \mathrm{R}_{\mathrm{C}}(\mathrm{A}) \to \mathrm{R}_{\mathrm{C}}(\mathrm{A}')$。

若 $\alpha_{1}:\mathbf{A}_{1}\to\mathbf{A}^{\prime}$ 是 C-代数的同态，则有 $(\alpha\circ\alpha_{1})_{*}=\alpha_{1*}\circ\alpha_{*}$。

**b)** 令 $\mathbf{K}_0(\mathbf{C}) = \mathbf{R}_{\mathbf{C}}(\mathbf{C})$。结构同态 $\varepsilon: \mathbf{C} \to \mathbf{A}$ 定义了同态 $\varepsilon_*: \mathbf{R}_{\mathbf{C}}(\mathbf{A}) \to \mathbf{K}_0(\mathbf{C})$。若存在 C-代数的同态 $\gamma: \mathbf{A} \to \mathbf{C}$，则 $\gamma_*: \mathbf{K}_0(\mathbf{C}) \to \mathbf{R}_{\mathbf{C}}(\mathbf{A})$ 是 $\varepsilon_*$ 的右逆。

**c)** 设 $\gamma: \mathrm{C} \to \mathrm{C}'$ 是环同态。若 E 是 $\operatorname{Rep}_{\mathrm{C}}(\mathrm{A})$ 型的 A-模，则 $\gamma^{*}\mathrm{E} = \mathrm{C}' \otimes_{\mathrm{C}} \mathrm{E}$ 是 $\mathrm{A}_{\mathrm{C}'}$-模，且是 $\operatorname{Rep}_{\mathrm{C}'}(\mathrm{A}_{\mathrm{C}'})$ 型的，其中 $\mathrm{A}_{\mathrm{C}'} = \mathrm{C}' \otimes_{\mathrm{C}} \mathrm{A}$，且 [E] $\mapsto [\gamma^{*}\mathrm{E}]$ 定义了同态 $\gamma^{*}: \mathrm{R}_{\mathrm{C}}(\mathrm{A}) \to \mathrm{R}_{\mathrm{C}'}(\mathrm{A}_{\mathrm{C}'})$。若 $\gamma_{1}': \mathrm{C}' \to \mathrm{C}_{1}$ 是另一个环同态，则有 $(\gamma_{1} \circ \gamma)^{*} = \gamma_{1}^{*} \circ \gamma^{*}$。

**d)** 设 E $\xrightarrow{f}$ F $\xrightarrow{g}$ G 是 A-模的同态，令 $h = g \circ f$。构造 A-模的一个正合列

$$
(*) \quad 0 \rightarrow \operatorname{Ker} (f) \rightarrow \operatorname{Ker} (h) \rightarrow \operatorname{Ker} (g) \rightarrow \operatorname{Coker} (f) \rightarrow \operatorname{Coker} (h) \rightarrow \operatorname{Coker} (g) \rightarrow 0.
$$

由此推出：若 $f$ 与 $g$ 都是单射，且 $\operatorname{Coker}(f)$ 与 $\operatorname{Coker}(g)$ 都是 $\operatorname{Rep}_{\mathbb{C}}(\mathbf{A})$ 型的，则 $\operatorname{Coker}(h)$ 是 $\operatorname{Rep}_{\mathbb{C}}(\mathbf{A})$ 型的，并且我们有

$$
[ \operatorname{Coker} (h) ] = [ \operatorname{Coker} (f) ] + [ \operatorname{Coker} (g) ]
$$

在 $R_{C}(A)$ 中。

## 解答

**a)** 限制标量不改变底层 $C$-模，并保持短正合列。故它把表示类和定义 Grothendieck 群的正合关系分别送到同类和同关系，得到 $\alpha_*$。两次限制是沿复合限制，所以有反向复合律。

**b)** $\varepsilon_*$ 忘掉 $A$ 的作用。若有 $C$-代数同态 $\gamma:A\to C$，则 $\gamma\varepsilon=\operatorname{Id}_C$，由 a) 得 $\varepsilon_*\gamma_*=\operatorname{Id}$。

**c)** 有限投射模是有限自由模的直和因子，故换基后仍有限投射。正合表示列的商在 $C$ 上投射，所以其底层 $C$-模正合列分裂；因此任意换基均保持这些正合列。由自然的 $(c'\otimes a)(d'\otimes e)=c'd'\otimes ae$ 定义换基作用，于是能降到 Grothendieck 群。张量的结合识别给所写复合律。

**d)** 指明 (*) 的非平凡箭头：$\ker h\to\ker g$ 送 $e\mapsto f(e)$；$\ker g\to\operatorname{coker}f$ 把 $y$ 取模 $f(E)$；$\operatorname{coker}f\to\operatorname{coker}h$ 由 $g$ 诱导；末箭头是自然商。第一项的像正是核；第二项的核是 $\ker g\cap f(E)$，正来自 $\ker h$。若 $g(y)\in h(E)$，则 $g(y-f(e))=0$ 对某个 $e$ 成立，故中间亦正合。末端的核由 $g(F)/h(E)$ 给出，显然是上一个像，且末箭头满。若 $f,g$ 单，则只余三个余核的短正合列，底层 $C$-模因末项投射而分裂，故中项也是有限投射。该正合列正给题述类的等式。

---
