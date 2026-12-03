## 题面

设 K 为一个域，A 为乘积环 $K^{N}$ ，a 为 A 的理想 $K^{(N)}$ ，B 为环 A/a。证明 a 是投射 A-模但不是有限生成的，尽管 $a_{(B)} = \{0\}$ 。

## 解答

以 $e_i$ 表示第 $i$ 个坐标为 $1$ 而其他坐标为 $0$ 的元。每个 $e_i$ 幂等，故 $Ae_i$ 是自由模 $A=Ae_i\oplus A(1-e_i)$ 的直和因子，因而投射。有限支集条件给出
$$
\mathfrak a=\bigoplus_i Ae_i.
$$
投射模的直和投射（可将求提升的问题分别在各直和分量上解决），故 $\mathfrak a$ 投射。任何有限个元素的支集之并有限，生成的子模也只在这些坐标可能非零，不能生成其余的 $e_i$，故 $\mathfrak a$ 非有限生成。

对任意 $x\in\mathfrak a$，令 $e$ 是其支集上的特征函数，则 $e\in\mathfrak a$ 且 $x=ex$，从而 $\mathfrak a^2=\mathfrak a$。因此 $(A/\mathfrak a)\otimes_A\mathfrak a\simeq \mathfrak a/\mathfrak a^2=0$。

---
