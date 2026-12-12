## 题面

**第 1 题**

**(a)** 证明若 $\mathfrak{a}$ 是一个 $\neq 0$ 的 Dedekind 整环 $\mathbf{A}$ 中的理想，则环 $\mathbf{A} / \mathfrak{a}$ 是主理想环（代数第七章 § 1 习题 5）（注意 $\mathbf{A} / \mathfrak{a}$ 是半局部的，并仿照第 2 节命题 1 论证）。再次推出 $\mathbf{A}$ 的每个分式理想至多由两个元素生成（参见习题 11 (a)）。

**(b)** 在多项式环 $\mathbf{A} = k[\mathbf{X},\mathbf{Y}]$ 中（其基域为 $k$），令 $\mathfrak{m}$ 为理想 $\mathbf{AX} + \mathbf{AY}$。证明对每个整数 $n$，理想 $\mathfrak{m}^n$ 的最小生成元数为 $n + 1$。

## 解答

**(a)** 对非零真理想 $\mathfrak a$，写 $\mathfrak a=\prod_{i=1}^r\mathfrak p_i^{e_i}$。中国剩余定理给
$$
A/\mathfrak a\simeq\prod_i A/\mathfrak p_i^{e_i}
\simeq\prod_i A_{\mathfrak p_i}/\mathfrak p_i^{e_i}A_{\mathfrak p_i},
$$
因为在每个因子中 $\mathfrak p_i$ 之外的元已可逆。右边各因子是离散赋值环的商，所有理想都是极大理想的幂，故全为主理想；有限直积的理想逐因子构成，亦为主理想。$\mathfrak a=A$ 时零商同样成立。

给非零整理想 $I$ 取 $0\ne x\in I$。由上式 $I/Ax$ 为 $A/Ax$ 中的主理想，取一个生成元的提升 $y\in I$，得 $I=Ax+Ay$。对分式理想清去公共分母即得同样结论。

**(b)** 对 $n\ge0$，$\mathfrak m^n$ 由 $n+1$ 个次数恰为 $n$ 的单项式 $X^iY^{n-i}$ 生成。它们在 $\mathfrak m^n/\mathfrak m^{n+1}$ 上成 $k$ 基，故任何生成系模 $\mathfrak m^{n+1}$ 后都需要至少 $n+1$ 项。所以上界恰好达到。

---
