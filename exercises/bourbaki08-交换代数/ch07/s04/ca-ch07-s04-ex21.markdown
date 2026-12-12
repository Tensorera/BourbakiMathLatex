## 题面

**第 21 题**

设 P 为 Dedekind 整环 A 上的投射模。证明若 P 不是有限生成的，则它是自由的。（据习题 20，可把 P 写成无限直和 $\bigoplus_{\lambda} (\mathfrak{b}_{\lambda} \oplus \mathfrak{c}_{\lambda})$，其中，对每个 $\lambda, \mathfrak{b}_{\lambda}$ 与 $\mathfrak{c}_{\lambda}$ 都是 A 的理想。利用习题 19，有 $\mathbf{P} = \mathbf{L} \oplus \mathbf{Q}$，其中 $\mathbf{L}$ 同构于 $\mathbf{A}^{(I)}$（I 为无限集），而 $\mathbf{Q} = \bigoplus_{\alpha \in I} \mathfrak{a}_{\alpha}$，其中诸 $\mathfrak{a}_{\alpha}$ 是 A 的理想。然后应用《代数》第 II 章 § 2 习题 3。）

## 解答

由习题 20，$P$ 是非零理想的直和（略去零项）。既然它不是有限生成模，指标集无限，可以分成二元组。每一对应用习题 19，得到
$$
P\simeq A^{(I)}\oplus\bigoplus_{i\in I}\mathfrak a_i
$$
其中 $I$ 无限，各 $\mathfrak a_i$ 可逆。对每个 $i$，习题 19 给出 $\mathfrak a_i\oplus\mathfrak a_i^{-1}\simeq A^2$，所以可数无限自由模同构于可数多个 $\mathfrak a_i\oplus\mathfrak a_i^{-1}$ 的直和。把额外的一个 $\mathfrak a_i$ 吸收到这些可数个 $\mathfrak a_i$ 直和项中，得到 $A^{(\mathbf N)}\oplus\mathfrak a_i\simeq A^{(\mathbf N)}$。又 $I$ 无限，$I$ 与 $I\times\mathbf N$ 等势。故把 $A^{(I)}$ 写成 $I$ 份可数无限自由模，逐份吸收对应的 $\mathfrak a_i$。所以 $P\simeq A^{(I)}$ 自由。

---
