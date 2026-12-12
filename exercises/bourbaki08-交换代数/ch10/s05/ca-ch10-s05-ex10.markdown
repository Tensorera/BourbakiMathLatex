## 题面

**第 10 题**

在以下习题中，用 B* 表示 A-模 Hom $_{A}$(B, A)，并赋予其自然的 B-模结构。

设 A 为离散赋值环，v 为其赋范赋值，K 为其分式域。考虑一个 Noether A-代数 B，它带有 A-代数同态 $\varepsilon:B\to A$。用 I 表示 $\varepsilon$ 的核，J 表示其在 B 中的零化子。

**a)** 证明下列条件等价：

**(i)** $\Lambda$-模 $1 / I^2$ 是有限长度的；

**(ii)** $K \otimes_{A} B$ 在极大理想 $K \otimes_{A} I$ 处的局部环（作为 K-代数）同构于 K；

**(iii)** 我们有 $\mathrm{K}\otimes_{\mathrm{A}}\mathrm{B} = (\mathrm{K}\otimes_{\mathrm{A}}\mathrm{I})\oplus (\mathrm{K}\otimes_{\mathrm{A}}\mathrm{J})$

以下假设这些条件满足；用 $\gamma(B, \varepsilon)$（或简作 $\gamma(B)$）表示 A-模 $I/I^{2}$ 的长度，用 $\eta(B, \varepsilon)$（或简作 $\eta(B)$）表示 A-模 $A/\varepsilon(J)$ 的长度。

**b)** 设 b 为 B 的一个含于 I 的理想；考虑 A-代数 $B' = B/b$ 以及同态 $\varepsilon': B' \to A$（由 $\varepsilon$ 导出）。证明 $B'$ 也满足 a) 的条件，且有 $\gamma(B', \varepsilon') \leqslant \gamma(B, \varepsilon)$ 与 $\eta(B', \varepsilon') \leqslant \eta(B, \varepsilon)$。

**c)** 假设 A-模 B 是有限型自由的。证明 J 是秩 1 自由的 A-模，是 B 的一个直和因子，且 $\mathrm{Tr}_{\mathrm{B / A}}(x) = \varepsilon (x)$ 对每个 $x\in J$ 成立。

**d)** 进而假设 B 是 Gorenstein 环；用 $\ell$ 表示 B-模 B* 的一个基（§ 3, 习题 5），用 δ 表示 B 在 A 上的微差理想的一个生成元（习题 7, b)）。证明等式 η(B) = v(ε(δ))（证明 $\ell$(J) 等于 A，并利用 c)）。

**e)** 置于 $b$ 的情形，且 $\mathfrak{b} \neq 0$；假设 A-代数 B 与 B' 都是有限且平坦的，且 B 是 Gorenstein 环。证明有 $\eta(B') < \eta(B)$（注意 J 在 B/ $\mathfrak{m}_{A}$ B 中的像是 B/ $\mathfrak{m}_{A}$ B 的底座，故含于 $\mathfrak{b}/\mathfrak{m}_{A}\mathfrak{b}$）。

## 解答

**a)** $I/I^2$ 有限于 $A$，因为 $I$ 有限生成且 $B$ 在商上的作用经 $\varepsilon$。有限长度等价于张量 $K$ 后为零。记 $C=B\otimes_A K$、$\mathfrak r=IC$，则这恰是 $\mathfrak r=\mathfrak r^2$，等价于 $\mathfrak r C_\mathfrak r=0$（局部 Nakayama 及 $\mathfrak r/\mathfrak r^2$ 经 $C/\mathfrak r=K$ 作用）。于是局部环是 $K$。若 $\mathfrak r C_\mathfrak r=0$，有限生成性给某个 $s\notin\mathfrak r$ 杀掉 $\mathfrak r$。置 $e=s/\varepsilon(s)$，则 $e\mathfrak r=0$、$\varepsilon(e)=1$，故 $e^2=e$，且 $C=\mathfrak r\oplus Ke$、$\operatorname{Ann}\mathfrak r=Ke$。因 $I$ 有限生成，零化子与平坦局部化相容，所以 $Ke=JC$。反过来理想直和给同一幂等元及局部域。题中 $1/I^2$ 读作 $I/I^2$。

**b)** $I/I^2\twoheadrightarrow I'/I'^2$，长度不增，且仍在 a) 的情况。$J$ 的像包含于 $J'$，故 $\varepsilon(J)\subseteq\varepsilon'(J')$，长度同样不增。

**c)** 在 $K$ 上 $J$ 秩一。若 $\varpi b\in J$（$\varpi$ 为均匀化元），由 $B$ 无挠可知 $b\in J$，所以 $J$ 饱和，$B/J$ 有限无挠，因而自由。这使 $J$ 是自由秩一的直因子。对 $x\in J$，乘法为 $b\mapsto\varepsilon(b)x$，一个秩一算子，其迹为 $\varepsilon(x)$。

**d)** 有限平坦 Gorenstein 代数的对偶是秩一局部自由，且 $B$ 为半局部，故可取单个基 $\ell$。它给完美乘积配对。$J$ 在配对同构下对应恰好消掉 $I$ 的泛函：一个泛函消掉 $I$ 时，其对应元乘任何 $i\in I$ 都与全体 $B$ 配对为零，所以乘积为零。这些泛函为 $A\varepsilon$，在 $1$ 处取值就是 $\ell(J)=A$。选 $\ell(j)=1$ 的生成元，c) 给 $\varepsilon(j)=\operatorname{Tr}(j)=\ell(\delta j)=\varepsilon(\delta)$。故 $\eta=v(\varepsilon(\delta))$。

**e)** 严格不等式须有 $B$ 局部，或要求 $\mathfrak b$ 在与 $\varepsilon$ 对应的局部分量非零。原字面反例为 $B=A\times A$、$\varepsilon$ 第一投影、$\mathfrak b=0\times A$。这时两个 $\eta$ 都是零。

设 $B$ 局部。$\overline B=B/\varpi B$ 是 Artin 局部 Gorenstein，其 socle 一维。$J$ 饱和且秩一，所以 $J$ 在 $\overline B$ 的像非零；它杀掉 $\overline B$ 的极大理想（即 $I$ 的像），故为 socle。因 $B'$ 平坦，$\mathfrak b/\varpi\mathfrak b$ 嵌入 $\overline B$；若 $\mathfrak b\ne0$，它非零并含 socle。取 $J$ 的生成元 $j$ 和 $b\in\mathfrak b$ 使 $j-b=\varpi u$。在 $B'$ 中 $\varpi\bar u=\bar j$，故无挠性使 $\bar u\in J'$。又 $\varepsilon'(\bar u)=\varepsilon(j)/\varpi$，赋值比 $\eta(B)$ 小一，故严格下降。

---
