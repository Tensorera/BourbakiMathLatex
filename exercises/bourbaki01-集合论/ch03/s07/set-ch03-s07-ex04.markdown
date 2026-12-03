## 题面

设 I 是一个没有最大元素的非空有向集，并设 F 为所有满足以下性质的序列的集合： $x = (\alpha_1, \alpha_2, \ldots, \alpha_{2n-1}, \alpha_{2n})$ 由偶数个元素组成 $\geqslant 2$ 且元素取自 I：(i) $\alpha_{2i-1} < \alpha_{2i}$ 对于 $1 \leqslant i \leqslant n$ ；(ii) $\alpha_{2i-1} \leqslant \alpha_{2j-1}$ 对于 $1 \leqslant j < i \leqslant n$ 。集合 F 非空。令 $r(x) = \alpha_{2n-1}$ , $s(x) = \alpha_{2n}$ 。整数 $n$ 称为 $x$ 的长度.

(a) 对于每一个 $\alpha \in I$ ，让 $E_{\alpha}$ 是由所有这样的 $x \in F$ （满足 $r(x) = \alpha$ ）所组成的集合。那么 $E_{\alpha}$ 不为空。对于 $\alpha \leqslant \beta$ （在 $I$ 中），我们定义一个映射 $f_{\alpha \beta}$ （从 $E_{\beta}$ 到由 $I$ 的元素组成的所有有限序列的集合中），如下：如果

$$
x = \left(\alpha_ {1}, \dots , \alpha_ {2 n - 1}, \alpha_ {2 n}\right) \in \mathrm{E} _ {\beta},
$$

让 $j$ 是使得 $\alpha \leqslant \alpha_{2j - 1}$ 的最小指标；然后

$$
f _ {\alpha \beta} (x) = (\alpha_ {1}, \dots , \alpha_ {2 j - 2}, \alpha , \alpha_ {2 j}).
$$

证明 $f_{\alpha \beta}(\mathrm{E}_{\beta}) = \mathrm{E}_{\alpha}$ 以及 $(\mathrm{E}_{\alpha}, f_{\alpha \beta})$ 是相对于 $\mathbf{I}$ 的集合逆系统.

(b) 证明如果 $x_{\alpha} \in \mathbf{E}_{\alpha}$ 并且 $x_{\beta} \in \mathbf{E}_{\beta}$ 使得存在一个指标 $\gamma$ 满足 $\gamma \geqslant \alpha$ 并且 $\gamma \geqslant \beta$ ，以及一个元素 $x_{\gamma} \in \mathbf{E}_{\gamma}$ 满足 $x_{\alpha} = f_{\alpha \gamma}(x_{\gamma})$ 并且 $x_{\beta} = f_{\beta \gamma}(x_{\gamma})$ ，那么，在 $x_{\alpha}$ 与 $x_{\beta}$ 具有相同长度的条件下，我们有 $s(x_{\alpha}) = s(x_{\beta})$ .

(c) 从（b）推出，如果 $\mathbf{E} = \lim \mathbf{E}_{\alpha}$ 非空，且若 $y = (x_{\alpha}) \in \mathbf{E}$ ，则元素 $s(x_{\alpha})$ 所组成的集合是可数的且在 $\mathbf{I}$ 中共尾.

(d) 设 I 为不可数集合 A 的所有有限子集构成的集合，按包含关系排序。证明 I 没有可数的共尾子集，并由此从 (c) 推出一个集合逆系统的例子 $(\mathbf{E}_{\alpha}, f_{\alpha\beta})$ ，在其中 $E_{\alpha}$ 是非空的，且 $f_{\alpha\beta}$ 是满射的，但对其有 $E = \lim E_{\alpha} = \phi$ .

(e) 从(d)推导出一个映射逆系统的例子 $u_{\alpha}: \mathbf{E}_{\alpha} \to \mathbf{E}_{\alpha}'$ ，使得每个 $u_{\alpha}$ 是满射但 $\lim u_{\alpha}$ 不是满射（令每个 $\mathbf{E}_{\alpha}'$ 由单个元素组成）。

## 解答

---
