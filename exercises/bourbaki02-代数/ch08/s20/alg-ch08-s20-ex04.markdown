## 题面

保留习题 3 的假设。

a) 证明：若 A 是一个弗罗贝尼乌斯环（VIII, 第 53 页，习题 9），则有 $\operatorname{Card}(\mathrm{I}_{\alpha}) = \operatorname{Card}(\mathrm{I}_{\sigma(\alpha)})$（对每个 $\alpha \in R$）。并证明其逆。

b) 一个交换域上的有限次数代数是弗罗贝尼乌斯环，当且仅当它的正则表示同构于它的余正则表示（利用习题 3, c)）。

## 解答

a) 简单左类型 $\alpha$ 的余长度就是对应块 $\mathbf M_{|I_\alpha|}(D_\alpha)$ 的阶。根据习题 3(a)，其 $A$-对偶为右类型 $\sigma(\alpha)$，余长度为 $|I_{\sigma(\alpha)}|$。因此在自内射前提下，Frobenius 条件与两者相等完全等价（题中置换也须在该前提下定义）。

b) 若是 Frobenius，习题 3(c) 将余正则分量 $D_K(Q_i)$ 配给正则的类型 $\sigma(\alpha)$，a) 的计数使总直和同构。反过来若 $A\simeq A^*$ 为左模，同构由 $1$ 的像 $t$ 给出，配对 $t(yx)$ 两侧非退化。$t$ 的核因而既不含非零左理想也不含非零右理想。对左理想 $I$，$t(Ix)=0$ 等价于 $Ix=0$，因为 $Ix$ 为左理想；右边同理。故配对正交就是零化子，双正交给自内射。再由 3(c) 和 Krull–Schmidt 比较两直和的分量数，得到 a) 的等式，故为 Frobenius。

---
