## 题面

**第 9 题** ¶

设 A 为环，并设 (L, d) 为一个由有限生成自由 A-模组成的有界复形，它在次数 < 0 处为零。我们打算证明下列条件等价：

**(i)** 有 $\mathrm{H}_i(\mathrm{L}) = 0$ （对 $i > 0$ ）；

**(ii)** 有 $\operatorname{prof}_{\mathrm{A}}(\mathfrak{d}(d_i); \mathrm{A}) \geqslant i$ 且 $\operatorname{rg}(d_i) + \operatorname{rg}(d_{i+1}) = \operatorname{rg}_{\mathrm{A}}(\mathrm{L}_i)$ （对每个 $i \geqslant 1$ ）。

**a)** 证明只需对环 A 是 Noether 的情形证明这一命题（考虑由矩阵 $d_{i}$ （对 $i \geqslant 1$ ）的系数所生成的 A 的子环）。以下假设这个条件成立。

**b)** 若 A 是一个维数为 0 的局部环，证明 (ii) 蕴含 (i)（利用习题 8, b)）。

**c)** 假设环 A 是局部的，条件 (ii) 成立，且 $\operatorname{Supp}(\mathrm{H}_i(\mathrm{L})) = \{\mathfrak{m}_{\mathrm{A}}\}$ （对 $i \geqslant 1$ ）。证明 $\mathrm{H}_i(\mathrm{L}) = 0$ （对 $i \geqslant 0$ ）（设 $p$ 为使 $\mathfrak{d}(d_p) \neq \mathrm{A}$ 的最大整数；由习题 8, b) 推出 $\mathrm{H}_i(\mathrm{L}) = 0$ （对 $i > p$ ），然后由习题 8, a) 以及命题 3 的推论 2 （ $n^{\circ} 2$ ）推出复形 $0 \to L_p / B_p(L) \to L_{p-1} \to \ldots \to L_0$ 在次数 $>0$ 处是零调的）。

**d)** 证明蕴含关系 (ii)⇒(i)（化为 A 是局部的情形，并对 dim(A) 用归纳法论证）。

**e)** 我们假设复形 L 在次数 > 0 处是零调的。设 p 为与 A 相伴的一个素理想。证明对每个 $i \geqslant 1$ ，(Coker $d_{i}$ )p 是一个自由 Ap-模，其秩为 $\sum_{p \geqslant i-1} (-1)^{p} \operatorname{rg}_{\mathrm{A}}(\mathrm{L}_{p})$ ；此外，我们有 $\operatorname{rg}((d_{i})_{\mathfrak{p}}) = \sum_{p \geqslant i} (-1)^{p-i} \operatorname{rg}_{\mathrm{A}}(\mathrm{L}_{p})$ 以及 $\mathfrak{d}((d_{i})_{\mathfrak{p}}) = A_{\mathfrak{p}}$ （习题 8）。

$f)$ 于是我们有 $\operatorname{rg}(d_i) = \sum_{p \geqslant i} (-1)^{p - i} \operatorname{rg}_A(L_p)$ ，从而有 $\operatorname{rg}(d_i) + \operatorname{rg}(d_{i+1}) = \operatorname{rg}_\mathrm{A}(L_i)$ （对每个 $i \geqslant 1$ ）。

$g)$ 设 $i$ 为一个整数 $\geqslant 1$ ，并设 $\mathfrak{p}$ 为 $\mathrm{A}$ 的一个素理想。证明条件 $\mathrm{dp}_{\mathrm{A}_{\mathfrak{p}}}(H_0(L)_{\mathfrak{p}}) \geqslant i$ 等价于 $\mathfrak{d}(d_i)A_{\mathfrak{p}} \neq A_{\mathfrak{p}}$ ，亦即 $\mathfrak{d}(d_i) \subset \mathfrak{p}$ （利用习题 8, a)）。利用 § 1, 第 5 节的命题 8 以及定理 1，推出有 $\operatorname{prof}_{\mathrm{A}}(\mathfrak{d}(d_i); A) \geqslant i$ ，这就证明了蕴含关系 (i) $\Rightarrow$ (ii)。

## 解答

---
