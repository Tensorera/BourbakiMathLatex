## 题面

**第 7 题** ¶

设 A 为局部 Macaulay 环，M 为有限生成的 Macaulay A-模。用 $r(M)$（相应地，$t(M)$）表示 $\kappa_{A}$-向量空间 $\kappa_{A} \otimes_{A} M$（相应地，$\operatorname{Ext}_{A}^{p}(\kappa_{A}, M)$，其中 $p = \operatorname{prof}(M)$）的维数，参见 § 1 习题 16。

**a)** 假设 A 具有对偶化模 $\Omega$；设 $M' = \operatorname{Ext}_A^c(M, \Omega)$，其中 $c = \dim(A) - \dim_A(M)$。证明等式 $r(M') = t(M)$ 与 $t(M') = r(M)$（借助 § 3 命题 7 化为 $c = 0$ 的情形，再对一个极大割序列取商化为 A 为 Artin 环的情形，并利用 § 8 命题 6）。

**b)** 由此推出有 $t(\mathrm{M}_{\mathfrak{p}}) \leqslant t(\mathrm{M})$ 对每个 $\mathfrak{p} \in \operatorname{Spec}(\mathrm{A})$ 成立（借助 § 2 习题 2 与 § 1 习题 16 化为 A 完备的情形，并应用 a)）。

**c)** 为使模 M 是对偶化的，必须且只需它是忠实的且 $t(\mathrm{M}) = 1$（化为 A 完备的情形；应用 a) 与定理 1 的推论）。

## 解答

**a)** 记 $c=\dim A-\dim_A M$。在 $\operatorname{Ann}_A M$ 中选长 $c$ 的 $A$-正则序列（其 grade 为 $c$）；换环把 $M'$ 识别为 $M$ 在商环上的对偶化模值的 Hom，$M$ 与 $M'$ 的生成元数及类型不变。这里类型只用到深度首次非零的 Bass 数，亦可用任一模正则的参数序列取商后的底座维数计算。故可假设 $M$ 为极大 Cohen–Macaulay 模。此时 $M'=\operatorname{Hom}_A(M,\Omega)$ 也是极大 Cohen–Macaulay 模，且双对偶为 $M$。取公共参数序列；它在这些模上都正则。利用 $\operatorname{Ext}^{>0}_A(M,\Omega)=0$ 及逐次换环，对偶和取商相容，因而化为 Artin 局部环。此时 Matlis 对偶把模的底座对偶成对偶模的剩余域商，也把剩余域商对偶成对偶模的底座。比较两边维数即得。

**b)** 有对偶化模时，若 $\mathfrak p$ 属于 $M$ 的支撑，Cohen–Macaulay 条件与维数公式给 $\dim A_{\mathfrak p}-\dim_{A_{\mathfrak p}}M_{\mathfrak p}=c$，故 $M'_{\mathfrak p}$ 是 a) 中用于 $M_{\mathfrak p}$ 的对偶。于是 $t(M_{\mathfrak p})=r(M'_{\mathfrak p})\le r(M')=t(M)$。在支撑外类型取零。一般情形先完备化，完备 Cohen–Macaulay 局部环有对偶化模。取 $\mathfrak p\widehat A$ 的一个极小素 $\mathfrak q$；平坦局部映射 $A_{\mathfrak p}\to\widehat A_{\mathfrak q}$ 的闭纤维为零维。类型的平坦局部换基公式说明新类型为旧类型乘以该纤维的类型，故不会变小；而 $t(\widehat M)=t(M)$。在完备环使用已证不等式。

**c)** 对偶化模忠实且类型为 $1$。反之可完备化，因为忠实性、类型以及成为对偶化模的 Bass 数判据都在完备化下成立并可下降。忠实性使 $M$ 成为极大 Cohen–Macaulay 模。由 a) 其规范对偶 $M'$ 循环，且由双对偶得 $\operatorname{Ann}M'=\operatorname{Ann}M=0$。故 $M'\simeq A$；再对偶得到 $M\simeq\Omega$。

---
