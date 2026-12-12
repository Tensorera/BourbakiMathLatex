## 题面

**第 15 题**

设 A 为 Noether 局部环，M 为一个具有有限内射维数的有限生成 A-模。

**a)** 设 $\mathfrak{p} \in \operatorname{Supp}(M)$ 。证明等式 $\operatorname{prof}(A) = \operatorname{prof}(A_{\mathfrak{p}}) + \dim(A/p)$ 。（设 $p = \operatorname{prof}(A_{\mathfrak{p}})$ 且 $q = \dim(A/p)$ ；注意有 $p = \operatorname{di}_{A_{\mathfrak{p}}} (M_{\mathfrak{p}})$ ，从而 $\operatorname{Ext}_{A_{\mathfrak{p}}}^{p}(\kappa(\mathfrak{p}), M_{\mathfrak{p}}) \neq 0$ ，故依 § 1, 第 7 节的引理 3 有 $\operatorname{Ext}_{A}^{p+q}(\kappa_A, M) \neq 0$ ，这蕴含 $\operatorname{prof}(A) = \operatorname{di}_A(M) = p + q$ 。）若 $\operatorname{Supp}(M) = \operatorname{Spec}(A)$ ，则 A 是 Macaulay 环。

**b)** 证明等式 grade(M) + dim(M) = prof(A)（利用 a) 以及 § 1 的习题 15）。

## 解答

**a)** 在 $\mathfrak p\in\operatorname{Supp}M$ 处，非零有限模 $M_\mathfrak p$ 有限内射维。Bass 公式给其内射维 $a=\operatorname{prof}A_\mathfrak p$，且 $\operatorname{Ext}^a_{A_\mathfrak p}(\kappa(\mathfrak p),M_\mathfrak p)\ne0$。沿长度 $b=\dim A/\mathfrak p$ 的素链，用 §1 第 7 段引理 3 传播到 $\operatorname{Ext}^{a+b}_A(\kappa_A,M)\ne0$。所以 $a+b\le\operatorname{id}_A M=\operatorname{prof}A$。反向由环的深度局部化不等式得出，故相等。全支撑时选使 $\dim A/\mathfrak p=\dim A$ 的极小素点，那里环深度为零，于是 $\operatorname{prof}A=\dim A$。

**b)** grade 等于 $\inf_{\mathfrak p\in\operatorname{Supp}M}\operatorname{prof}A_\mathfrak p$。由 a) 这就是 $\operatorname{prof}A-\sup_{\mathfrak p\in\operatorname{Supp}M}\dim(A/\mathfrak p)=\operatorname{prof}A-\dim M$。

---
