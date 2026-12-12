## 题面

**第 15 题**

设 A 为 Noether 局部环，并设 M 为一个有限生成 A-模。证明不等式

$$
\operatorname{prof} (A) \leqslant \operatorname{grade} (M) + \dim (M) \leqslant \dim (A).
$$

（对整数 $g = \text{grade}(M)$ 用归纳法证明第一个不等式，利用第 7 节命题 13 的推论 2 处理 $g = 0$ 的情形，然后考虑 Ann(M) 的一个 A-正则元素。至于第二个不等式，注意有 grade(M) ≤ prof(A $_{p}$ )（对每个 p ∈ Supp(M)）。）

## 解答

设 $M\ne0$（从而各数有限）。记 $I=\operatorname{Ann}M$、$g=\operatorname{prof}_A(I;A)$。若 $g=0$，取包含 $I$ 的相伴素理想 $\mathfrak q$。深度局部化上界给 $\operatorname{prof}A\le\dim(A/\mathfrak q)\le\dim M$。若 $g>0$，取 $A$-正则元 $x\in I$。过到 $A/(x)$ 后，环深度和 $M$ 的 grade 均减一（对后者用相对深度公式，且商环中同一生成元的 Koszul 计算不变），$M$ 维数保持。归纳即得第一个不等式。

对 $\mathfrak p\in\operatorname{Supp}M$，有 $g\le\operatorname{prof}A_\mathfrak p\le\dim A_\mathfrak p$；选 $\dim(A/\mathfrak p)=\dim M$，将两段素链连接给 $\dim A_\mathfrak p+\dim(A/\mathfrak p)\le\dim A$，得到第二个不等式。

---
