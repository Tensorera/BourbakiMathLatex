## 题面

¶ 设 X 是完全正则空间，βX 是它的斯通–切赫紧化。给环 A = C(X; R) 赋以习题 14 中定义的拓扑 C。对每个 f ∈ A，用 V(f) 表示 X 的子集 $\overline{f}^{-1}(\mathrm{o})$ 在 βX 中的闭包。对 A 的每个子集 M，用 V(M) 表示 ∩f ∈ M V(f)。对 βX 的每个子集 Y，用 ℑ(Y) 表示使 Y ⊂ V(f) 的一切 f ∈ A 所成之集，且用 ℑ(x) 代替 ℑ(\{x\})。我们有 V(f) = ∅，当且仅当 f 是 A 中的单位。

a) 若 $f, g$ 是 $\mathbf{A}$ 中使 $\overline{f}^{-1}(\mathrm{o}) \cap \overline{g}^{-1}(\mathrm{o}) = \emptyset$ 的两个元素，证明 $\mathrm{V}(f) \cap \mathrm{V}(g) = \emptyset$ 。[考察函数 $|f| / (|f| + |g|)$ 。由此推出：对每个子集 $\mathbf{M}$ （ $\mathbf{A}$ 的），我们有 $\mathrm{V}(\mathbf{M}) = \mathrm{V}(\mathfrak{a})$ ，其中 $\mathfrak{a}$ 是 $\mathbf{M}$ 在 $\mathbf{A}'$ 中生成的理想。

b) 证明：对 $\beta X$ 的每个子集 Y，$\Im(Y)$ 是 A 的理想[利用 a)]，且 $\mathrm{V}(\Im(\mathrm{Y}))$ 是闭包 $\overline{Y}$ （Y 在 $\beta X$ 中的）。

c) 设 $u \in \mathbf{A}$ 使 $u(x) > 0$ 对一切 $x \in \mathbf{X}$ 成立，并设 $g \in \mathbf{A}$ 。证明存在 $f \in \mathbf{A}$ ，使得 $|f - g| \leqslant u$ 且使得 $\mathbf{V}(f)$ 是 $\mathbf{V}(g)$ 的一个邻域。[定义 $f$ 等于 $g + u$ （当 $g(x) + u(x) < 0$ 时），等于 $g - u$ （当 $g(x) - u(x) > 0$ 时），否则等于 $o$ ；考察函数 $f' = \inf ((u + g)^+, (u - g)^-)$ 并利用 $a)$ 。]

d) 设 $\mathfrak{a}$ 是 $\mathbf{A}$ 的理想。证明：若 $f\in\mathbf{A}$ 使 $\mathbf{V}(f)$ 是 $\mathbf{V}(\mathfrak{a})$ 的一个邻域，则 $f\in\mathfrak{a}$ 。[首先注意存在 $g \in \mathfrak{a}$ 使 $\mathbf{V}(g)$ 含于 $\mathbf{V}(f)$ 的内部，然后考察函数 $h$ （定义在 $\mathbf{X}$ 上）：它等于 $f(x) / g(x)$ （当 $f(x) \neq 0$ 时），而等于 $0$ （当 $f(x) = 0$ 时）。]

e) 由 c) 与 d) 推出：$\Im(\mathrm{V}(\mathfrak{a})) = \overline{\mathfrak{a}}$ 对 A 的每个理想 $\mathfrak{a}$ 成立。[首先证明 $\mathrm{V}(\mathbf{M}) = \mathrm{V}(\overline{\mathbf{M}})$ 对 A 的所有子集 M 成立，用反证法论证。]由此推出：对 $\beta\mathrm{X}$ 的每个子集 Y，$\Im(\mathrm{Y})$ 是 A 的闭理想。[注意 $\Im(\mathrm{Y}) = \Im(\mathrm{V}(\Im(\mathrm{Y})))$ 。]

f) 利用 e) 证明：$x \to \Im(x)$ 是 $\beta X$ 到 A 的（必然是闭的）极大理想所成之集上的双射。A 的一个理想是闭的，当且仅当它是诸极大理想的一个交。环 A 无根。

## 解答

---
