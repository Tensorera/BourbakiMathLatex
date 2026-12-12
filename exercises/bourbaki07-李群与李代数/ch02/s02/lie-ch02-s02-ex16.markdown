## 题面

**第 16 题** ¶

设 K 是一个 Q-代数。若 g 是一个李代数，用 U(g) 表示其包络代数，用 σ 表示 g 到 U(g) 的典范映射，并用 S(g) 表示 K-模 g 的对称代数。存在唯一的线性映射

$$
\eta (\mathfrak {g}): \mathrm{S} (\mathfrak {g}) \rightarrow \mathrm{U} (\mathfrak {g})
$$

满足 $\eta (\mathfrak{g})(x^n) = \sigma (x)^n$ 对所有 $x\in \mathfrak{g}$ 和所有 $n\in \mathbf{N}$ 均成立。于是

$$
\eta (\mathfrak {g}) (x _ {1} \dots x _ {n}) = \frac {1}{n !} \sum_ {s \in \mathfrak {S} _ {n}} \sigma (x _ {s (1)} \dots x _ {s (n)}), \quad x _ {i} \in \mathfrak {g}.
$$

我们拟证明 $\eta(g)$ 是双射。

**(a)** 证明 $\eta(g)$ 是满射；当 K-模 $g$ 是自由模时，证明它是双射（使用庞加莱–伯克霍夫–维特定理）。

**(b)** 令 $\mathfrak{h}$ 是 $\mathfrak{g}$ 的一个理想。令 $\mathfrak{s}_{\mathfrak{h}}$（相应地，$\mathfrak{u}_{\mathfrak{h}}$）表示 $S(\mathfrak{g})$（相应地，$U(\mathfrak{g})$ 的双边理想）中由 $\mathfrak{h}$（相应地，$\sigma(\mathfrak{h})$）生成的理想。下图

$$
\begin{array}{c} 0 \to s _ {\mathfrak {h}} \to S (g) \to S (g / \mathfrak {h}) \to 0 \\ \downarrow^ {\eta (g)} \quad \downarrow^ {\eta (g / \mathfrak {h})} \\ 0 \to u _ {\mathfrak {h}} \to U (g) \to U (g / \mathfrak {h}) \to 0 \end{array}
$$

图交换，且其各行正合。由此推出 $\tilde{u}_{\mathfrak{h}}$，即 $s_{\mathfrak{h}}$ 在 $\eta(g)$ 下的像，包含于 $u_{\mathfrak{h}}$ 中；并且 $\tilde{u}_{\mathfrak{h}} = u_{\mathfrak{h}}$，只要 $\eta(g)$ 和 $\eta(g/h)$ 是单射（特别地，当模 $g$ 和 $g/h$ 是自由模时）。

**(c)** 取 $\mathfrak{g}$ 为具有基本族 $(\mathbf{X}_1, \ldots, \mathbf{X}_n, \mathrm{H})$ 的自由李代数，其中 $n \geqslant 0$，并令 $\mathfrak{h}$ 为由 H 生成的 $\mathfrak{g}$ 的理想。证明 $\mathfrak{g}$ 和 $\mathfrak{g} / \mathfrak{h}$ 是自由模。由此推出在该情形下 $\tilde{\mathfrak{u}}_{\mathfrak{h}} = \mathfrak{u}_{\mathfrak{h}}$。特别地，存在 $x \in \mathfrak{s}_{\mathfrak{h}}$，使得 $(\eta(\mathfrak{g}))(x) = \sigma(\mathbf{X}_1) \ldots \sigma(\mathbf{X}_n) \sigma(\mathrm{H})$。

**(d)** 回到一般情形。证明 $\mathfrak{u}_{\mathfrak{h}}$ 作为 $\mathrm{K}$-模由形如 $\sigma(x_1) \ldots \sigma(x_n)\sigma(h)$ 的元素生成，其中 $n \geqslant 0$、$x_i \in \mathfrak{g}$ 且 $h \in \mathfrak{h}$（注意 $\mathfrak{u}_{\mathfrak{h}}$ 与由 $\mathfrak{h}$ 生成的左理想重合）。利用 (c) 证明这种元素属于 $\tilde{\mathfrak{u}}_{\mathfrak{h}}$（使用从自由李代数到 $\mathfrak{g}$ 的适当同态）。推出 $\tilde{\mathfrak{u}}_{\mathfrak{h}} = \mathfrak{u}_{\mathfrak{h}}$。

**(e)** 证明若 $\eta(g)$ 是双射，则 $\eta(g/h)$ 也是双射。最后推出，对每个李代数 $g, \eta(g)$ 都是双射（将 $g$ 写成一个自由李代数的商），并且典范同态

$$
\omega : \mathsf {S} (\mathfrak {g}) \to \operatorname{gr} \mathrm{U} (\mathfrak {g}) \quad (\text { cf.   Chapter   I,   } \S 2, \text {   no.   } 6)
$$

是同构（Q-代数上李代数的“庞加莱–伯克霍夫–维特定理”）。

## 解答

极化恒等式说明对角幂 $x^n$ 张成各 $S^n(\mathfrak g)$：将 $\bigl(\sum_{i\in J}x_i\bigr)^n$ 按子集 $J$ 作交错和，得 $n!x_1\cdots x_n$。题给平均式是对称的多线性式，故通过对称代数，满足规定且是唯一的。

**(a)** 在 $U(\mathfrak g)$ 中交换相邻原始因子只改变一个较低长度的括号项。故任一长度 $n$ 的单词模去长度至多 $n-1$ 后等于所有排列的平均，即一个 $\eta$ 的像。按长度归纳，$\eta$ 在每个滤子项上均满射。若 $\mathfrak g$ 自由，PBW 定理表明 $\eta$ 在关联分次上为恒等的典范同构，故也单射。

**(b)** 对称代数与包络代数的泛性质分别给出 $S(\mathfrak g/\mathfrak h)=S(\mathfrak g)/\mathfrak s_{\mathfrak h}$、$U(\mathfrak g/\mathfrak h)=U(\mathfrak g)/\mathfrak u_{\mathfrak h}$，证明横行正合。平均公式在映射下保持，故图交换，$\eta(\mathfrak s_{\mathfrak h})\subset\mathfrak u_{\mathfrak h}$。若 $\eta(\mathfrak g/\mathfrak h)$ 单射，则对任一 $u\in\mathfrak u_{\mathfrak h}$，取 (a) 给出的原像 $s$，其在 $S(\mathfrak g/\mathfrak h)$ 的像为零，故 $s\in\mathfrak s_{\mathfrak h}$。这特别给出题设两个竖映射均单射时的等号。

**(c)** 自由李代数由 Hall 基可知为自由模，杀掉生成元 $H$ 后的商是由 $X_1,\ldots,X_n$ 自由生成的李代数，也为自由模。由 (a)、(b) 得所求等号及给定单词的原像（$n=0$ 也包含在内）。

**(d)** $U(\mathfrak g)\sigma(\mathfrak h)$ 是左理想，又对每个生成元 $x\in\mathfrak g$ 右乘稳定，因为
$\sigma(h)\sigma(x)=\sigma(x)\sigma(h)+\sigma([h,x])$ 且 $[h,x]\in\mathfrak h$。故它就是所给双边理想，并由题列单词线性张成。对其中每个单词，将 (c) 的自由李代数通过 $X_i\mapsto x_i,H\mapsto h$ 映到 $\mathfrak g$。该映射把生成理想送入 $\mathfrak h$，且 $\eta$ 的平均式自然相容，故 (c) 的原像送到 $\mathfrak s_{\mathfrak h}$，并给出该单词的原像。于是两理想像相等。

**(e)** 由 (d)，若 $\eta(\mathfrak g)$ 双射，它在左右核之间也是双射，因而降到商后双射。任一李代数都是自由李代数的商，自由李代数是自由模，所以 (a) 给出其 $\eta$ 双射，进而推出一般结果。最后 $\eta$ 尊重滤子，且 (a) 表明它在各滤子项上满射，故其逆也尊重滤子。关联分次中的映射把 $x_1\cdots x_n$ 送到 $\sigma(x_1)\cdots\sigma(x_n)$ 的首项，因为所有排列只差低次项。这正是典范代数映射 $\omega$，故 $\omega$ 为同构。

---
