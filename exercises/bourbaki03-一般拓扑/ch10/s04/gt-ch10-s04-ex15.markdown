## 题面

¶ 设 X 是完全正则空间，βX 是它的斯通–切赫紧化。给环 A = C(X; R) 赋以习题 14 中定义的拓扑 C。对每个 f ∈ A，用 V(f) 表示 X 的子集 $\overline{f}^{-1}(\mathrm{o})$ 在 βX 中的闭包。对 A 的每个子集 M，用 V(M) 表示 ∩f ∈ M V(f)。对 βX 的每个子集 Y，用 ℑ(Y) 表示使 Y ⊂ V(f) 的一切 f ∈ A 所成之集，且用 ℑ(x) 代替 ℑ(\{x\})。我们有 V(f) = ∅，当且仅当 f 是 A 中的单位。

a) 若 $f, g$ 是 $\mathbf{A}$ 中使 $\overline{f}^{-1}(\mathrm{o}) \cap \overline{g}^{-1}(\mathrm{o}) = \emptyset$ 的两个元素，证明 $\mathrm{V}(f) \cap \mathrm{V}(g) = \emptyset$ 。[考察函数 $|f| / (|f| + |g|)$ 。由此推出：对每个子集 $\mathbf{M}$ （ $\mathbf{A}$ 的），我们有 $\mathrm{V}(\mathbf{M}) = \mathrm{V}(\mathfrak{a})$ ，其中 $\mathfrak{a}$ 是 $\mathbf{M}$ 在 $\mathbf{A}'$ 中生成的理想。

b) 证明：对 $\beta X$ 的每个子集 Y，$\Im(Y)$ 是 A 的理想[利用 a)]，且 $\mathrm{V}(\Im(\mathrm{Y}))$ 是闭包 $\overline{Y}$ （Y 在 $\beta X$ 中的）。

c) 设 $u \in \mathbf{A}$ 使 $u(x) > 0$ 对一切 $x \in \mathbf{X}$ 成立，并设 $g \in \mathbf{A}$ 。证明存在 $f \in \mathbf{A}$ ，使得 $|f - g| \leqslant u$ 且使得 $\mathbf{V}(f)$ 是 $\mathbf{V}(g)$ 的一个邻域。[定义 $f$ 等于 $g + u$ （当 $g(x) + u(x) < 0$ 时），等于 $g - u$ （当 $g(x) - u(x) > 0$ 时），否则等于 $o$ ；考察函数 $f' = \inf ((u + g)^+, (u - g)^-)$ 并利用 $a)$ 。]

d) 设 $\mathfrak{a}$ 是 $\mathbf{A}$ 的理想。证明：若 $f\in\mathbf{A}$ 使 $\mathbf{V}(f)$ 是 $\mathbf{V}(\mathfrak{a})$ 的一个邻域，则 $f\in\mathfrak{a}$ 。[首先注意存在 $g \in \mathfrak{a}$ 使 $\mathbf{V}(g)$ 含于 $\mathbf{V}(f)$ 的内部，然后考察函数 $h$ （定义在 $\mathbf{X}$ 上）：它等于 $f(x) / g(x)$ （当 $f(x) \neq 0$ 时），而等于 $0$ （当 $f(x) = 0$ 时）。]

e) 由 c) 与 d) 推出：$\Im(\mathrm{V}(\mathfrak{a})) = \overline{\mathfrak{a}}$ 对 A 的每个理想 $\mathfrak{a}$ 成立。[首先证明 $\mathrm{V}(\mathbf{M}) = \mathrm{V}(\overline{\mathbf{M}})$ 对 A 的所有子集 M 成立，用反证法论证。]由此推出：对 $\beta\mathrm{X}$ 的每个子集 Y，$\Im(\mathrm{Y})$ 是 A 的闭理想。[注意 $\Im(\mathrm{Y}) = \Im(\mathrm{V}(\Im(\mathrm{Y})))$ 。]

f) 利用 e) 证明：$x \to \Im(x)$ 是 $\beta X$ 到 A 的（必然是闭的）极大理想所成之集上的双射。A 的一个理想是闭的，当且仅当它是诸极大理想的一个交。环 A 无根。

## 解答

记 \(Z(f)=f^{-1}(0)\subset X\)，\(V(f)=\overline{Z(f)}^{\,\beta X}\)。函数为单位恰当它处处非零，也就恰当 \(V(f)=\varnothing\)。

**(a)** 若 \(Z(f)\cap Z(g)=\varnothing\)，函数 \(|f|/(|f|+|g|)\) 连续有界，在这两个零集上分别取 \(0,1\)，故其 Stone–Čech 延拓分离二者闭包。因此 \(V(f)\cap V(g)=\varnothing\)。

事实上 \(V(f)\cap V(g)=\overline{Z(f)\cap Z(g)}^{\,\beta X}=V(f^2+g^2)\)。若某点 \(p\) 位于左边而不在交之闭包中，取 \(\beta X\) 上连续 \(b:\beta X\to[0,1]\)，令 \(b(p)=0\)，在该闭包上 \(b=1\)。令 \(h=(b|_X-1/2)^+\)，则 \(Z(h)=\{b\le1/2\}\cap X\)，其包含某个 \(p\)-邻域在 \(X\) 中的迹，并避开 \(Z(f)\cap Z(g)\)。于是 \(p\) 同时在两个不相交零集 \(Z(f)\cap Z(h)\) 和 \(Z(g)\cap Z(h)\) 的闭包中，违反前段。这也证明了该公式的有限版本。

若 \(f_1,\ldots,f_m\in M\)，则它们的公共零集包含于任何 \(\sum_i a_i f_i\) 的零集。所以 \(V(M)\subset V(\sum_i a_i f_i)\)，由有限交公式得到。反向由 \(M\) 包含在生成的理想中，故 \(V(M)=V(\mathfrak a)\)。

**(b)** 若 \(Y\subset V(f)\cap V(g)\)，有限交公式及 \(Z(f)\cap Z(g)\subset Z(f+g)\) 说明 \(f+g\in\Im(Y)\)。取负不改零集，乘任意连续函数只能扩大零集，故 \(\Im(Y)\) 为理想。显然 \(\overline Y\subset V(\Im(Y))\)。若 \(p\notin\overline Y\)，在 \(\beta X\) 上取连续 \(b:\beta X\to[0,1]\)，使其在 \(\overline Y\) 为零而 \(b(p)=1\)。令 \(h=(b|_X-1/2)^+\)。由 \(X\) 稠密，\(V(h)\) 包含开集 \(\{b<1/2\}\)，故包含 \(\overline Y\)，而 \(V(h)\subset\{b\le1/2\}\) 不含 \(p\)。于是 \(h\in\Im(Y)\)，将 \(p\) 排除，得 \(V(\Im(Y))=\overline Y\)。

**(c)** 取 \(f=\operatorname{sgn}(g)\max(|g|-u,0)\)，这是连续函数，也可写成 \((g-u)^+-(-g-u)^+\)，且 \(|f-g|\le u\)。其零集为 \(\{|g|\le u\}\)。令 \(h=(u-|g|)^+\)，则 \(Z(h)=\{|g|\ge u\}\) 与 \(Z(g)\) 不交，所以由 (a) \(V(h)\cap V(g)=\varnothing\)。开集 \(\beta X\setminus V(h)\) 包含 \(V(g)\)，其 \(X\) 中的迹包含在 \(Z(f)\) 内，因此由 \(X\) 的稠密性，此开集包含在 \(V(f)\) 中。故 \(V(f)\) 是 \(V(g)\) 的邻域。

**(d)** 由紧性，\(V(\mathfrak a)\subset\operatorname{int}V(f)\) 蕴含存在有限个 \(g_i\in\mathfrak a\) 使 \(\bigcap_i V(g_i)\subset\operatorname{int}V(f)\)。令 \(g=\sum_i g_i^2\in\mathfrak a\)，则 \(V(g)\) 就是该有限交。因为 \(V(f)\cap X=Z(f)\)，\(Z(g)\) 被包含在 \(Z(f)\) 的内部。令 \(k=f/g\) 于 \(X\setminus Z(g)\)，并在 \(Z(g)\) 令 \(k=0\)。在 \(Z(g)\) 的邻域中 \(f\) 恒零，使 \(k\) 在该处也连续。故 \(f=kg\in\mathfrak a\)。

**(e)** 首先若 \(g\in\overline M\)（第 14 题的拓扑）而 \(p\notin V(g)\)，可用 (b) 的分离构造取 \(h\)，使 \(p\in V(h)\) 且 \(V(h)\cap V(g)=\varnothing\)。正连续函数 \(u=(|g|+|h|)/2\) 在 \(Z(h)\) 上等于 \(|g|/2\)。故任意满足 \(|f-g|\le u\) 的 \(f\) 与 \(h\) 无公共零点，由 (a) 得 \(p\notin V(f)\)。因该邻域与 \(M\) 相交，可知 \(p\notin V(M)\)。这证明 \(V(M)=V(\overline M)\)。

因而 \(\overline{\mathfrak a}\subset\Im(V(\mathfrak a))\)。若 \(g\) 属右边，任给 \(u>0\)，由 (c) 取 \(|f-g|\le u\) 且 \(V(f)\) 为 \(V(g)\) 的邻域，因 \(V(\mathfrak a)\subset V(g)\)，(d) 表明 \(f\in\mathfrak a\)。故 \(g\in\overline{\mathfrak a}\)。最后由 (b) 及 \(\Im(Y)=\Im(\overline Y)\)，有 \(\Im(Y)=\Im(V(\Im(Y)))=\overline{\Im(Y)}\)，所以闭。

**(f)** 任一真理想 \(\mathfrak a\) 有 \(V(\mathfrak a)\ne\varnothing\)，否则由紧性和有限交公式，可找 \(\mathfrak a\) 中一个有限平方和的 \(V\) 为空，它是单位，矛盾。故任一极大理想包含于某个 \(\Im(p)\)，后者是真理想，因而相等。由 \(V(\Im(p))=\{p\}\)，任何真理想若包含 \(\Im(p)\) 也必须包含于 \(\Im(p)\)，故每个 \(\Im(p)\) 极大，且 \(p\) 的表示唯一。按 (e)，闭理想正是这些极大理想的交。全体极大理想的交只有零函数，因为已经包含 \(X\) 中各点评价核，故 Jacobson 根为零。

---
