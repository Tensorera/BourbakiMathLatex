## 题面

设 I 是一个有向集，并令 $(\mathbf{E}_{\alpha})_{\alpha \in \mathbf{I}}$ 是一族格，使得每个 $\mathbf{E}_{\alpha}$ ，赋予相反的序后，是诺特集（§ 6，第 5 号）。对于每一对指标 $(\alpha, \beta)$ （ I 中满足 $\alpha \leqslant \beta$ 者），让

$$
f _ {\alpha \beta}: \mathbf {E} _ {\beta} \rightarrow \mathbf {E} _ {\alpha}
$$

是一个递增映射，并假设 $(\mathbf{E}_{\alpha}, f_{\alpha\beta})$ 是相对于 I 的集合的逆向系统。对每个 $\alpha \in I$ 让 $G_{\alpha}$ 是 $E_{\alpha}$ 的非空子集，使得 (i) $G_{\alpha}$ 中任何两个不同的元素都不是可比较的，(ii) $f_{\alpha\beta}(G_{\beta}) = G_{\alpha}$ 每当 $\alpha \leqslant \beta$ ， (iii) 对每个 $\alpha \leqslant \beta$ 以及每个 $x_{\alpha} \in G_{\alpha}$ , $f_{\alpha\beta}(x_{\alpha})$ 有最大元素 $M_{\alpha\beta}(x_{\alpha})$ （在 $E_{\beta}$ 中），(iv) 每当 $\alpha \leqslant \beta$ ，如果 $h_{\beta} \in E_{\beta}$ 使得存在 $y_{\beta} \in G_{\beta}$ 使得 $y_{\beta} \leqslant h_{\beta}$ ，那么对于每个 $x_{\alpha} \in G_{\alpha}$ （满足 $x_{\alpha} \leqslant f_{\alpha\beta}(h_{\beta})$ ），存在 $x_{\beta} \in G_{\beta}$ 使得 $x_{\beta} \leqslant h_{\beta}$ 并且 $x_{\alpha} = f_{\alpha\beta}(x_{\beta})$ 。在这些条件下，子集逆系统 $(\mathbf{G}_{\alpha})$ 的逆极限非空。证明如下：

(a) 让 $J$ 是 $I$ 的一个有限子集。一个族 $(x_{\alpha})_{\alpha \in J}$ ，其中 $x_{\alpha} \in G_{\alpha}$ 对于所有 $\alpha \in J$ ，如果它满足以下两个条件，则称其为一致的：

(b) （i）若 $\alpha \in J$ , $\beta \in J$ , $\alpha \leqslant \beta$ ，那么 $x_{\alpha} = f_{\alpha \beta}(x_{\beta})$ ； (ii) 对于每个上界 $\gamma$ （ $J$ 在 $I$ 中的上界），存在 $x_{\gamma} \in G_{\gamma}$ 使得 $x_{\alpha} = f_{\alpha \gamma}(x_{\gamma})$ 对于所有 $\alpha \in J$ 。证明，对于每个上界 $\gamma$ （ $J$ 在 $I$ 中的上界），集合 $\bigcap_{\alpha \in J}^{-1} f_{\alpha \gamma}(x_{\alpha})$ 有一个最大元素，等于 $\inf_{\alpha \in J} (M_{\alpha \gamma}(x_{\alpha}))$ ；此外， $G_{\gamma}$ 与 $\bigcap_{\alpha \in J}^{-1} f_{\alpha \gamma}(x_{\alpha})$ 的交集是（由假设非空的）所有 $y_{\gamma} \in G_{\gamma}$ 使得

$$
y _ {\gamma} \leqslant \inf _ {\alpha \in J} \left(\mathbf {M} _ {\alpha \gamma} (x _ {\alpha})\right)
$$

的集合（利用条件(i)）。

(b) 让 $J$ 是 $I$ 的任意子集。一个族 $x_{J} = (x_{\alpha})_{\alpha \in J}$ ，其中 $x_{\alpha} \in G_{\alpha}$ 对于所有 $\alpha \in J$ ，称为一致的，如果 $x_{J}$ 的每个有限子族都是一致的。若 $J \neq I$ 并且如果 $\beta \in I - J$ ，证明存在 $x_{\beta} \in G_{\beta}$ ，使得该族 $x_{J \cup \{\beta\}} = (x_{\alpha})_{\alpha \in J \cup \{\beta\}}$ 是一致的。（利用(a)和条件(iv)，证明对每个有限子集 $F$ （ $J$ 的有限子集），如果 $\gamma$ 是 $F \cup \{\beta\}$ 的一个上界，那么 $f_{\beta \gamma} \left( G_{\gamma} \cap \bigcap_{\alpha \in F} f_{\alpha \gamma}(x_{\alpha}) \right)$ 是（非空的）所有 $y_{\beta} \in G_{\beta}$ ——它们 $\leqslant f_{\beta \gamma} \left( \inf_{\alpha \in F} (M_{\alpha \gamma}(x_{\alpha})) \right)$ ——所组成的集合。利用 $E_{\beta}$ 赋予相反序后是诺特集这一事实，接下来证明存在一个有限子集 $F_0$ （ $J$ 的有限子集）以及一个上界 $\gamma_0$ （ $F_0 \cup \{\beta\}$ 的上界），使得对于每个有限子集 $F$ （ $J$ 的有限子集）以及每个上界 $\gamma$ （ $F \cup \{\beta\}$ 的上界），我们拥有

$$
f _ {\beta \gamma} \left( \right.\inf _ {\alpha \in \mathbf {F}} \left(\mathrm{M} _ {\alpha j} (x _ {\alpha})\right) \geqslant f _ {\beta \gamma_ {0}} \left(\inf _ {\alpha \in \mathbf {F} _ {0}} \left(\mathrm{M} _ {\alpha \gamma_ {0}} (x _ {\alpha})\right)\right).
$$

然后证明每个元素 $x_{\beta} \in \mathbf{F}_{\beta}$ （它 $\leqslant f_{\beta \gamma_0} \left( \inf_{\alpha \in \mathbf{F}_0} (\mathbf{M}_{\alpha \gamma_0}(x_\alpha)) \right)$ ）都满足所需条件。

(c) 最后，通过证明存在一个指标集为整个 I 的一致族来完成证明。（对一致族 $x_{\mathbf{J}}$ 的集合通过关系“ $x_{\mathbf{J}}$ 是 $x_{\mathbf{K}}$ 的子族''进行排序，并应用（b）和佐恩引理。）

## 解答

按英文原版，(iii) 中取的是纤维 $f_{\alpha\beta}^{-1}(x_\alpha)$，最后所选 $x_\beta$ 属于 $G_\beta$。下面把定义后的重复小问标号按 (a)–(c) 处理。格只保证非空有限集的下确界，故 (a) 的最大元素结论取 $J$ 非空；空族在 (b)、(c) 中的相容性没有附加约束。若没有最大元，空纤维交作为全格也没有最大元。例如单指标、$E=\mathbb N$、$G=\{0\}$、过渡恒等，满足各假设但空交没有最大元。

**(a)** 取 $\gamma$ 为非空有限 $J$ 的上界，令
$$
Q_{J,\gamma}=\bigcap_{\alpha\in J} f_{\alpha\gamma}^{-1}(x_\alpha),\qquad
h_{J,\gamma}=\bigwedge_{\alpha\in J}M_{\alpha\gamma}(x_\alpha).
$$
由相容性，取 $y\in Q_{J,\gamma}\cap G_\gamma$。该 $y$ 不超过各纤维最大元，故 $y\le h_{J,\gamma}$。对每个 $\alpha$，单调性给出
$$
x_\alpha=f_{\alpha\gamma}(y)
\le f_{\alpha\gamma}(h_{J,\gamma})
\le f_{\alpha\gamma}(M_{\alpha\gamma}(x_\alpha))=x_\alpha.
$$
所以 $h_{J,\gamma}\in Q_{J,\gamma}$，且因为所有纤维交中的元素都在其下，它是最大元。若 $z\in G_\gamma$ 且 $z\le h_{J,\gamma}$，则每个 $f_{\alpha\gamma}(z)$ 在 $G_\alpha$ 中且不超过 $x_\alpha$，由反链条件只能等于 $x_\alpha$。这说明 $G_\gamma$ 中位于 $h_{J,\gamma}$ 之下的元素恰为要求的交。

**(b)** 若 $J$ 为空，任选 $x_\beta\in G_\beta$，单点族的相容性由各过渡映射在 $G$ 上满射得到。现设 $J\ne\varnothing$。对每个非空有限 $F\subset J$ 及 $F\cup\{\beta\}$ 的上界 $\gamma$，设
$$
t_{F,\gamma}=f_{\beta\gamma}(h_{F,\gamma}).
$$
由 (a)，$Q_{F,\gamma}\cap G_\gamma$ 的元素正是 $G_\gamma$ 中不超过 $h_{F,\gamma}$ 的元素。显然这些元素的像不超过 $t_{F,\gamma}$；反之由条件 (iv)，每个 $G_\beta$ 中不超过此值的元素都可如此提升。所以题给出的像恰是 $G_\beta\cap\{y:y\le t_{F,\gamma}\}$，且非空。

这些 $t_{F,\gamma}$ 组成向下有向的集合。事实上，对两组数据取 $F'=F_1\cup F_2$，再取 $\gamma'$ 为 $\gamma_1,\gamma_2$ 的共同上界。$h_{F',\gamma'}$ 的像在每个 $Q_{F_i,\gamma_i}$ 中，故不超过 $h_{F_i,\gamma_i}$，从而 $t_{F',\gamma'}\le t_{F_i,\gamma_i}$。$E_\beta$ 的相反序 Noether 意味此非空集具有极小元；向下有向又使极小元 $t_{F_0,\gamma_0}$ 实为最小元。任选 $x_\beta\in G_\beta$ 不超过它（上面的像非空）。则对任意 $F,\gamma$，$x_\beta\le t_{F,\gamma}$，所以 $x_\beta$ 与这些 $x_\alpha$ 在 $\gamma$ 层有共同提升。若 $F=\varnothing$，共同提升仅要求 $x_\beta$ 可提升，由 (ii) 保证。对任意可比较的两个指标，从共同提升再使用过渡复合律便得到正确的坐标相等。因此扩充族的每个有限子族都相容。

**(c)** 按延拓关系排序相容族。任一链的并仍相容，因为它的每个有限子族已同时落在链中的某个族内。Zorn 引理给出极大相容族，由 (b) 其指标集必为整个 $I$。对每对可比较指标，相容性即逆极限所需等式，故该族给出逆极限的一个点。

---
