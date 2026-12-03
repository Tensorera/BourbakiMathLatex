## 题面

设 A 为一个代数，I 为 A 的双边理想，$\mathrm{J}^{\mathrm{I}}(\mathrm{A})$ 为 A 的不包含 I 的本原理想所成的集合，$\widehat{A}^{I}$ 为不可约表示 $\pi \in \widehat{A}$ （满足 $\pi(I) \neq 0$ ）所成的集合。

**a)** 若 $\pi \in \widehat{\mathrm{A}}^{\mathrm{I}}$ ，则 $\pi | \mathrm{I} \in \widehat{\mathrm{I}}$ （I，第 12 页，引理 5，$a$ ））。若表示 $\pi$ 与 $\pi' \in \widehat{\mathrm{A}}$ 使得 $\pi | \mathrm{I}$ 与 $\pi'|\mathrm{I}$ 等价，则 $\pi$ 与 $\pi'$ 等价。（可以假设 $\pi(x) = \pi'(x)$ 对所有 $x \in \mathrm{I}$ 成立。于是，对每个 $y \in \mathrm{A}$ ，$\pi(y)$ 与 $\pi'(y)$ 在 $\sum_{x \in \mathrm{I}} \operatorname{Im} \pi(x)$ 上一致，而这个子空间等于 $\pi$ 的空间。）

**b)** 若 $\pi \in \widehat{\mathrm{I}}$ ，则 $\pi$ 可扩张为 $\widehat{\mathrm{A}}^{\mathrm{I}}$ 的一个元素。（设 R 为 I 的极大正则左理想。设 $g$ 为 I 模 R 的右单位元。假设 A 有单位元，证明关系式 $\mathrm{AR} + \mathrm{A}(1 - g) = \mathrm{A}$ 将导出 $g^2 \in \mathrm{R}$ 。因此 $\mathrm{AR} + \mathrm{A}(1 - g)$ 包含于 A 的一个极大左理想 M。证明 $\mathrm{M} \cap \mathrm{I} = \mathrm{R}$ 与 $\mathrm{M} + \mathrm{I} = \mathrm{A}$ 。）

**c)** 由 a) 与 b) 推出：映射 $I'\mapsto I'\cap I$ 是从 $\mathrm{J}^{\mathrm{I}}(\mathrm{A})$ 到 $\mathrm{J}(\mathrm{I})$ 上的同胚，且映射 $\pi\mapsto\pi|I$ 是从 $\widehat{A}^{I}$ 到 $\widehat{I}$ 上的同胚。

## 解答

a) 记表示空间为 $V$。$IV$ 为非零 $A$-子模，故 $IV=V$，而被 $I$ 消去的向量组成真 $A$-子模，故为零。若 $W$ 是非零 $I$-子模，取 $w\ne0$ 于其中，$Iw$ 为非零 $A$-子模，因而为 $V$；故限制不可约。两表示若在 $I$ 上相等，对 $a\in A$，它们在每个 $\pi(i)v$ 上都等于 $\pi(ai)v$，由 $IV=V$ 得全空间相等。等价情形先用等价同构识别两空间。

b) 对非零不可约 $I$-表示，仍有 $IV=V$ 且 $I$ 的公共零化子为零。定义
$$
a\Big(\sum_j i_j v_j\Big)=\sum_j (a i_j)v_j.
$$
若左边括号内为零，任意 $c\in I$ 作用于右边给出 $\sum_j (ca)i_j v_j=0$，因 $ca\in I$；公共零化子为零，所以右边为零。式子良定义，且从作用在 $i v$ 上立刻看出乘法性质及延拓性质。因限制不可约，延拓也不可约。

c) 核取交 $I$ 与限制相容。若两个延拓核在 $I$ 上相同，它们在 $A$ 上也相同：$a$ 杀死表示空间恰当 $aI$ 被消去，因 $IV=V$。所以交映射在本原理想上也是双射。对 $I$ 的理想 $K$，闭包络条件 $K\subset P\cap I$ 等价于 $P$ 包含 $K$ 在 $A$ 中生成的双边理想。对 $A$ 的理想 $J$，$J\subset P$ 又等价于 $J\cap I\subset P\cap I$，因为 $JI\subset J\cap I$ 且 $IV=V$。由两种闭包络条件得到同胚。按不可约表示空间由核映射定义的 Jacobson 拓扑，限制双射亦为同胚。

---
