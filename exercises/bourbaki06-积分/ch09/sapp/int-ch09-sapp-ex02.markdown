## 题面

设 E 是一个实 Hilbert 空间，Q 是 E 上一个连续正二次型，H 是 E 上的二次型 $x \mapsto \|x\|^2$。

**a)** 证明 $\operatorname{Tr}(\mathbf{Q}/\mathbf{H}) = \sum_{i \in I} \mathbf{Q}(e_i)$ 对 E 的每个标准正交基 $(e_i)_{i \in I}$ 成立。（设 $(a_1, \ldots, a_p)$ 是 E 中一个有限标准正交族；对每个 $\varepsilon > 0$，存在 I 的有限子集 J 与元素 $a_1', \ldots, a_p'$，它们是 $e_i$（对 $i \in J$）的线性组合，且满足 $\|a_j - a_j' \| < \varepsilon$（对 $1 \leqslant j \leqslant p$）；于是 $\sum_{j=1}^{p} \mathbf{Q}(a_j') \leqslant \sum_{i \in J} \mathbf{Q}(e_j) \leqslant \sum_{i \in I} \mathbf{Q}(e_i)$。由此推出 $\sum_{j=1}^{p} \mathbf{Q}(a_j) \leqslant \sum_{i \in I} \mathbf{Q}(e_i)$。）

**b)** 由 $a$ ) 推出 Prop. 3 的一个新证明。

**c)** 设 $\mathbf{E}_0$ 是 $\mathbf{E}$ 的一个稠密线性子空间，$\mathbf{Q}_0$（相应地，$\mathbf{H}_0$）是 $\mathbf{Q}$（相应地，$\mathbf{H}$）在 $\mathbf{E}_0$ 上的限制。证明 $\operatorname{Tr}(\mathbf{Q}/\mathbf{H}) = \operatorname{Tr}(\mathbf{Q}_0/\mathbf{H}_0)$。（设 $(e_1, \ldots, e_n)$ 是 $\mathbf{E}$ 中一个线性无关的序列，生成一个子空间 $\mathbf{F}$。用 $\mathbf{Q}_{\mathbf{F}}$（相应地，$\mathbf{H}_{\mathbf{F}}$）表示 $\mathbf{Q}$（相应地，$\mathbf{H}$）在 $\mathbf{F}$ 上的限制。利用 No. 1 的 Remark 3，证明 $\operatorname{Tr}(\mathbf{Q}_{\mathbf{F}}/\mathbf{H}_{\mathbf{F}})$ 是 $(e_1, \ldots, e_n)$ 的连续函数。）

## 解答

**a)** 由 Riesz 表示，存在有界正自伴算子 $A$ 使 $Q(x)=(Ax|x)$。取其正平方根 $B=A^{1/2}$。给定有限标准正交族 $(a_j)_{j=1}^p$，用 Parseval 及 Bessel 得
\[
\sum_{j=1}^p Q(a_j)
=\sum_i\sum_{j=1}^p |(a_j|B e_i)|^2
\le\sum_i\|Be_i\|^2
=\sum_i Q(e_i).
\]
右边可以是无穷，非负和均按有限子和上确界理解。对左侧所有正交族取上确界得一侧不等式。反侧将基的各有限子族代入迹定义，故为等式。

**b)** 对连续线性 $u:E\to F$ 取 $Q(x)=\|ux\|^2$，**a)** 直接给 $\operatorname{Tr}(Q/H)=\sum_i\|ue_i\|^2$。若 $(f_j)$ 是 $F$ 上的标准正交基，对各 $ue_i$ 应用 Parseval 再交换非负求和，
\[
\sum_i\|ue_i\|^2=\sum_{i,j}|(ue_i|f_j)|^2=\sum_j\|u^*f_j\|^2.
\]
这就是命题 3。

**c)** 限制只能减小迹。反之给定有限维 $F$ 的基 $(e_1,\ldots,e_m)$，其 $Q,H$ 的 Gram 矩阵随各基向量连续变化；$H$ 的矩阵在基线性无关时可逆。由 No. 1 注 3，限制迹为这两个矩阵所给的 $\operatorname{tr}(h^{-1}q)$，因而连续。以 $E_0$ 中的元任意逼近各向量，充分接近时仍线性无关，故 $F$ 上的迹可用 $E_0$ 中有限维子空间的迹逼近。对 $F$ 取上确界，给另一侧不等式。

---
