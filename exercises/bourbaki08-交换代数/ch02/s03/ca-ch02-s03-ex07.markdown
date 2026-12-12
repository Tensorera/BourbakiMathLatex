## 题面

**第 7 题**

设 A 是一个环，$(\mathrm{S}_{\lambda})_{\lambda \in L}$ 是 A 的乘性子集的一个族，使得对 A 的每个极大理想 m，存在 $\lambda \in L$ 满足 $m \cap S_{\lambda} = \varnothing$ （参看 §2 习题 8）。设 M、N 是两个 A-模，u: M → N 是一个同态。为使 u 是满射（相应地，单射、双射、零同态），必须且只需：对所有 $\lambda \in L$ ，$S_{\lambda}^{-1}u$ : $S_{\lambda}^{-1}M \to S_{\lambda}^{-1}N$ 是满射（相应地，单射、双射、零同态）。第 3 节定理 1 的诸推论可以怎样推广？

## 解答

由 §2 练习 8，$F=\bigoplus_\lambda S_\lambda^{-1}A$ 忠实平坦。核、余核、像在局部化下与原者的局部化相容。若每个 $S_\lambda^{-1}u$ 单射、满射或为零，则分别说明 $\ker u,\operatorname{coker}u,\operatorname{im}u$ 张量 $F$ 后为零，忠实性给出原模为零。双射由单射和满射合得，所有反向由平坦性或函子性得出。

因此定理 1 的各推论可将 $A_\mathfrak m$ 替换为全体 $S_\lambda^{-1}A$：$x\in N\subset M$ 当且仅当各局部化中的 $x/1$ 属于 $S_\lambda^{-1}N$（应用于 $A\to M/N$ 送 $1$ 到 $x+N$）；$M\to\prod_\lambda S_\lambda^{-1}M$ 单射；理想成员关系与整除关系可在这些局部化中检验。若 $A$ 是整环、$M$ 无挠，则忽略可能含 $0$ 的乘性集，其余局部化均典范嵌入 $\operatorname{Frac}(A)\otimes_A M$，且在其中 $M$ 等于各局部化的交（对这个大模中的子模 $M$ 使用成员判准）。最后，若 $A^n$ 的 $n$ 个元素生成它，则阵列 $u:A^n\to A^n$ 满射，在各局部化中判定 $u$ 单射，亦可再到其各极大理想处用局部有限秩判准，得所给生成系是基。

---
