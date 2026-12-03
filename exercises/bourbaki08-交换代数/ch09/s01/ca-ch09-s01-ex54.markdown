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

---
