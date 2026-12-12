## 题面

设 S 为符号 P、P-、X、X- 的集合， $x_1, \ldots, x_n$ ，这些字母 $x_i$ 权重为0，P和P-权重为1，X、X-权重为2。对于L(S)中的每个词A，我们如下定义A的方差：每个字母 $x_i$ ，并且符号 P、X 的方差为 0；符号 P⁻、X⁻ 的方差为 1；A 的方差是 A 中出现的符号的方差之和 *（在域 F₂ 中）*（换句话说，如果 A 包含偶数个方差为 1 的符号，则为 0，否则为 1）。

一个有符号阶梯型是L(S)中的一个平衡词A（第一章，附录，第3节），它满足以下两个条件之一：（1）A是其中一个字母 $x_i$ ； (2) 若 A 具有形式 $f\mathbf{A}_1\mathbf{A}_2 \ldots \mathbf{A}_p$ (第一章，附录，第3号，命题2的推论2)，其中 $f$ 是其中一个标志 $\mathsf{P}, \mathsf{P}^{-}, \mathsf{X}, \mathsf{X}^{-}, p$ 等于1或2，且 $\mathbf{A}_i$ ( $1 \leqslant i \leqslant p$ )是平衡词，则每一个 $\mathbf{A}_i$ 是带符号阶梯型；进一步，若 $f = \mathsf{X}$ ，那么 $\mathbf{A}_1$ 并且 $\mathbf{A}_2$ 的方差为0，且若 $f = \mathsf{X}^{-}$ ，那么 $\mathbf{A}_1$ 并且 $\mathbf{A}_2$ 方差为1。

一个带符号的阶梯型被称为协变的，如果它的方差为0；被称为逆变的，如果它的方差为1。如果在带符号的阶梯型A中，分别将P-和X-替换为P和X，我们得到阶梯型A*（§1，练习1）。阶梯型A*在n个项E₁上的每一个实现， \ldots，Eₙ 称为符号阶梯型 A 在 E₁ 上的一个实现， \ldots，Eₙ，并记为 A(E₁， \ldots，Eₙ）。

让 $\mathbf{E}_1, \ldots, \mathbf{E}_n, \mathbf{E}_1', \ldots, \mathbf{E}_n'$ 是集合，并令 $f_i$ 成为...的映射 $\mathbf{E}_i$ 进入。 $\mathbf{E}_i'$ ( $1 \leqslant i \leqslant n$ ）。证明：对每个定义在 $x_1, \ldots, x_n$ 上的带符号阶梯型 S，我们可以关联一个映射 $\{f_1, \ldots, f_n\}^{S}$ 满足以下性质：

(i) 如果S是协变的（相应地，逆变的），那么 $\{f_1, \ldots, f_n\}^{S}$ 是……的映射 $\mathrm{S}(\mathrm{E}_1, \ldots, \mathrm{E}_n)$ 进入。 $\mathrm{S}(\mathrm{E}_1', \ldots, \mathrm{E}_n')$ （分别为 $\mathrm{S}(\mathrm{E}_1', \ldots, \mathrm{E}_n')$ 进入。 $\mathrm{S}(\mathrm{E}_1, \ldots, \mathrm{E}_n)$ ).

(ii) 如果 S 是一个字母 $x_{i}$ ，那么 $\{f_1, \ldots, f_n\}^{S}$ 是 $f_{i}$ .

(iii) 若S是PT（相应地，P-T），且若 $g = \{f_1, \ldots, f_n\}^{\mathrm{T}}$ 是F到 $\mathbf{F}'$ ，那么 $\{f_1, \ldots, f_n\}^{S}$ 是 $g$ 到子集集合的扩展（分别是 $\overline{g}^1$ 到子集的集合。

(iv) 如果 S 是 XTU 或 X-TU，如果 $\{f_{1},\ldots,f_{n}\}^{T}$ 是一个映射 $g:F\to F'$ 并且如果 $\{f_{1},\ldots,f_{n}\}^{U}$ 是一个映射 $h:G\to G'$ ，那么 $\{f_{1},\ldots,f_{n}\}^{S}$ 是扩展 $g\times h:F\times G\to F'\times G'$ .

该映射 $\{f_1, \ldots, f_n\}^{S}$ 被称为的带符号典范扩张 $f_1, \ldots, f_n$ 对应于带符号的阶梯型S。若S是一个阶梯型（即，若 $\mathbb{P}^{-}$ 并且 $\mathbb{X}^{-}$ 不出现在 S 中），则带符号的典范扩张 $\{f_1, \ldots, f_n\}^{S}$ 等于 $\langle f_1, \ldots, f_n \rangle^{S}$ .

证明：如果 $f_{i}$ 是……的映射 $\mathbf{E}_i$ 进入。 $\mathbf{E}_i'$ ，并且如果 $f_{i}'$ 是……的映射 $\mathbf{E}_i'$ 进入。 $\mathbf{E}_i''$ ( $1 \leqslant i \leqslant n$ ），那么对于协变带符号阶梯类型 S，我们有

$$
\left\{f _ {1} ^ {\prime} \circ f _ {1}, \dots , f _ {n} ^ {\prime} \circ f _ {n} \right\} ^ {\mathrm{S}} = \left\{f _ {1} ^ {\prime}, \dots , f _ {n} ^ {\prime} \right\} ^ {\mathrm{S}} \circ \left\{f _ {1}, \dots , f _ {n} \right\} ^ {\mathrm{S}},
$$

而对于逆变带符号阶梯类型，我们有

$$
\left\{f _ {1} ^ {\prime} \circ f _ {1}, \dots , f _ {n} ^ {\prime} \circ f _ {n} \right\} ^ {\mathrm{S}} = \left\{f _ {1}, \dots , f _ {n} \right\} ^ {\mathrm{S}} \circ \left\{f _ {1} ^ {\prime}, \dots , f _ {n} ^ {\prime} \right\} ^ {\mathrm{S}}.
$$

推导出，如果 $f_i$ 是 $\mathbf{E}_i$ 到上 $\mathbf{E}_i'$ 并且如果 $f_i'$ 是其逆双射（ $1 \leqslant i \leqslant n$ ），则 $\{f_1, \ldots, f_n\}^S$ 是一个双射且 $\{f_1', \ldots, f_n'\}^S$ 其逆。此外，如果 $S^*$ 是（无符号）阶梯类型，对应于有符号阶梯类型 $S$ ，那么 $\{f_1, \ldots, f_n\}^S$ 等于 $\langle f_1, \ldots, f_n \rangle^{S^*}$ 或至 $\langle f_1', \ldots, f_n' \rangle^{S^*}$ 视情况而定 $S$ 是协变的或逆变的。

## 解答

设各子类型的映射已经构造。在字母处取 $f_i$；在 $\mathsf P$ 节点取子映射的直接像 $g_*$，在 $\mathsf P^-$ 节点取逆像 $g^*$；在两个积节点取子映射的直积 $g\times h$。在 $\mathsf X$ 下两个子映射均向前，积也向前；在 $\mathsf X^-$ 下两个子映射均向后，积也向后，而整个词的方差为 $1+1+1=1$。幂集的直接像保留方向，逆像反转方向，故四种规则都满足 (i)–(iv)，并按树归纳唯一确定扩张。无负号时与 §1 习题 1 的递归相同。

恒等映射在这些运算下仍是恒等映射。直接像满足 $(h\circ g)_*=h_*\circ g_*$，逆像满足 $(h\circ g)^*=g^*\circ h^*$；积上复合逐分量进行。由树归纳，方差为零时保留复合次序，为一时逆转次序，正是题中两式。把两个输入族取为互逆双射族，复合两式即得到互逆扩张。

最后对树归纳比较去掉负号的扩张。在 $\mathsf P^-$ 节点，双射的逆像就是反向双射的直接像，故在子树比较结果上把方向交换；在 $\mathsf X^-$ 节点，两分量都按反向双射的无符号扩张计算，取积后仍如此。其余节点保持对应方向。故协变时结果是 $S^*$ 对 $(f_i)$ 的扩张，逆变时是 $S^*$ 对 $(f_i')$ 的扩张。

---
