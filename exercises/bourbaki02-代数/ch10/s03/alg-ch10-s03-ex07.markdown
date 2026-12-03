## 题面

a) 使用习题 6 的记号，证明：若 M 是投射模，则有

$$
\lambda (\mathbf {M}) = - 1 \quad \text { or } \quad \lambda (\mathbf {M}) = + \infty .
$$

若 A 是左诺特环，则对每个 A-模 M，有 $\lambda(M) = -1$ 或 $\lambda(M) = +\infty$ 。 b) 若 a 是环 A 的一个左理想，且不是有限生成的，则 $A_s/a$ 是一个单演 A-模，它不具有有限表示，换句话说 $\lambda(A_s/a) = 0$ （参见 X，第 11 页，命题 6）。

c) 给出环 A 的一个单演左理想 a 的例子，使得 $A_{s}/a$ （它是有限表示的）容许一个对偶，该对偶不是有限生成的右 A-模。

d) 设 K 为一个交换域，E 为向量空间 $\mathbf{K}^{(\mathbf{N})}$ , $(e_n)$ 为 E 的典范基，T 为 E 的张量代数，因此它的一组基由有限乘积 $e_{i_1} e_{i_2} \ldots e_{i_k}$ 构成（ $k \geqslant 0$ , $i_j \in \mathbf{N}$ 对所有 $j$ ）。对给定的整数 $n$ ，设 b 为 T 的由乘积 $e_1 e_0, e_2 e_1, \ldots, e_n e_{n-1}$ 与 $e_{n+k} e_n$ （对所有 $k \geqslant 1$ ）生成的双边理想；设 A 为商环 T/b，并对每个整数 $m$ ，设 $a_{m}$ 为 $e_{m}$ 在 A 中的典范像。证明，若 $\mathbf{M} = \mathbf{A}_{s}/\mathbf{A}a_{0}$ ，则 $\lambda(\mathbf{M}) = n$ （注意，对 $m \leqslant n - 1$ ， $a_{m}$ 的左零化子是 $\mathbf{A}a_{m+1}$ ，并利用习题 6，b)）。

## 解答

a) 有限生成投射模是有限自由模的直和项，沿有限自由满射反复取核，核仍是有限生成投射模。左诺特环上，有限自由模的子模都有限生成，也可一直重复同样构造。非有限生成时按定义 $\lambda=-1$。

b) $A/\mathfrak a$ 由一个元素生成。若有有限表示，对有限自由满射 $A\to A/\mathfrak a$ 应用习题 6 b)，则 $\mathfrak a$ 有限生成，矛盾。

c) 取 $A=k[x,t_1,t_2,\ldots]/(xt_i:i\ge1)$、$\mathfrak a=Ax$。$A/\mathfrak a$ 有有限表示，而其对偶等同于 $\operatorname{Ann}(x)=(t_i:i\ge1)$。该理想在 $A/(x,(t_i)^2)$ 上有无限多独立生成元，故非有限生成。

d) 商环以不含所列禁用相邻对的词为基。右添 $a_m$ 时，一个非零基词消失恰当末字母与新字母构成禁用对；其余词的像彼此不同。故 $m<n$ 时 $\ker(\cdot a_m)=Aa_{m+1}$，而 $\ker(\cdot a_n)=\sum_{k\ge1}Aa_{n+k}$。用到各字母最后一个位置的划分，后者是无限多个非零左理想的直和，因此不有限生成。于是用 $a_0,\ldots,a_n$ 依次做微分，得到有限 $(n+1)$-表示，最后一个核不有限生成。由习题 6 b)，$\lambda(M)=n+1$。题给 $n$ 少计了从 $L_1$ 到 $L_0$ 的乘 $a_0$，例如 $n=0$ 时 $M=A/Aa_0$ 已有有限 $1$-表示。

---
