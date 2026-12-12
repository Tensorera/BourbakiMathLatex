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

英文原版第 251 页条件 (ii) 的符号为 $\nleqslant$：较晚的奇数位元素不满足“小于等于较早的奇数位元素”，即 $\alpha_{2i-1}\nleqslant\alpha_{2j-1}$（$j<i$）。斜线不可省略。例如按误印的 $\le$，在通常有序的 $\mathbb N$ 中取 $x=(2,3,1,2)\in E_1$，则 $f_{11}(x)=(1,3)\ne x$。

**(a)** 在有向集里，若一个元素没有严格更大的元素，它便是最大元素（对任何另一个元素取共同上界）。因此对每个 $\alpha$ 都可取 $\alpha'>\alpha$，故 $(\alpha,\alpha')\in E_\alpha$。写原序列为 $(r_1,s_1,\ldots,r_n,s_n)$。当 $\alpha\le\beta=r_n$，最小的满足 $\alpha\le r_j$ 的 $j$ 存在。用 $\alpha$ 代替最后保留的 $r_j$ 后仍有 $\alpha<s_j$，而最小性给出 $\alpha\nleq r_h$ 对每个 $h<j$，所以结果在 $E_\alpha$。

对 $\alpha=\beta$，原版 (ii) 保证每个前面的奇数位元素都不在 $\beta$ 之上，因此首次可截断处恰为末对，结果是恒等。对 $\alpha<\beta$，给定 $x\in E_\alpha$，任何原奇数位元素都不在 $\beta$ 之上：较早项若在其上，就也在 $\alpha$ 之上，与 (ii) 矛盾，最后一项 $\alpha$ 也不在其上。故可在 $x$ 后追加一对 $(\beta,\beta')$（$\beta<\beta'$），得到 $E_\beta$ 中的元素，而截断回 $\alpha$ 恰得到 $x$，证明满射。若 $\alpha\le\beta\le\gamma$，同一原序列中第一次达到 $\alpha$ 的位置不迟于第一次达到 $\beta$ 的位置。若更早，先截断到 $\beta$ 不影响此位置；若相同，先改为 $\beta$ 后仍在该位置第一次达到 $\alpha$，且保存同一偶数位元素。故 $f_{\alpha\beta}f_{\beta\gamma}=f_{\alpha\gamma}$。

**(b)** 若 $x_\alpha,x_\beta$ 都由同一 $x_\gamma$ 截断，且长度相等，则二者保留到 $x_\gamma$ 的同一对为止，末尾偶数位均为该对中的原值。因此 $s(x_\alpha)=s(x_\beta)$。

**(c)** 对相容族中任意两项，取共同的指标上界并用 (b)。所以每种长度至多给出一种 $s$ 值，所有 $s$ 值构成可数集合。又对每个 $\alpha$，$\alpha=r(x_\alpha)<s(x_\alpha)$，故这些值共尾。

**(d)** 若有限子集偏序的一个可数族共尾，它们的并应包含每个单点集的元素，即等于整个 $A$。但可数个有限集的并可数，与 $A$ 不可数矛盾。该偏序有向且无最大元，故 (a) 产生满射的非空逆系统，而 (c) 证明其逆极限为空。

**(e)** 令每个 $E'_\alpha=\{*\}$，过渡映射恒等，并让 $u_\alpha:E_\alpha\to E'_\alpha$ 为唯一映射。每个 $u_\alpha$ 都满射且与过渡相容，但极限映射是 $\varnothing\to\{*\}$，不满射。

---
