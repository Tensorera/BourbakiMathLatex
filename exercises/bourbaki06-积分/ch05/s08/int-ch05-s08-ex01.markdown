## 题面

设 $\mathrm{T}, \mathrm{T}'$ 为两个局部紧空间，$\mu$ 为 $\mathrm{T}$ 上的正测度，$\mu'$ 为 $\mathrm{T}'$ 上的正测度。证明：若测度 $\mu'$ 有界，则投影 $\mathrm{pr}_1$ 把 $\mathrm{T} \times \mathrm{T}'$ 映到 $\mathrm{T}$ 上，它是 $(\mu \otimes \mu')$ -逆紧映射，且 $\mathrm{pr}_1(\mu \otimes \mu') = a \cdot \mu$，其中 $a = \mu'(\mathrm{T}')$。由此给出一个 $(\mu \otimes \mu')$ -可忽略子集（含于 $\mathrm{T} \times \mathrm{T}'$）的例子，使它在 $\mathrm{T}$ 上的投影不是 $\mu$ -可测的。

## 解答

令 $\lambda=\mu\otimes\mu'$。每个非负 $f\in\mathcal K(T)$ 满足
\[
\int f\circ\operatorname{pr}_1\,d\lambda
=\int_T f\,d\mu\int_{T'}1\,d\mu'
=a\int_T f\,d\mu,
\]
由非负函数的乘积积分公式。给定 $T$ 中紧集 $K$，以这样的 $f$ 控制 $\mathbf1_K$，即知其原像的上积分有限，所以投影为 $\lambda$-适当，像测度是 $a\mu$。

例如取两因子均为 $[0,1]$ 且均取 Lebesgue 测度，另取一个 Lebesgue 不可测集 $V\subset[0,1]$。$V\times\{0\}$ 包含于乘积零集 $[0,1]\times\{0\}$，而其投影是 $V$。

---
