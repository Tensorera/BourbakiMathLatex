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

---
