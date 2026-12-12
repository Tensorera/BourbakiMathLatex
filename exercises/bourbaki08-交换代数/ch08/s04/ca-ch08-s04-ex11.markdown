## 题面

**第 11 题** ¶

我们拟证明习题 9, d) 的断言 MC1、MC2、MC3（Macaulay 定理）。令 $l \in \mathbf{N}$、$\mathbf{A} \subset \mathcal{M}_l$，并令 $p$ 为使 $\mathbf{A} \subset [\mathbf{X}_p^l]$ 的最小整数。我们将对 $p$ 作归纳来证明 MC2。

**a)** 证明 $p = 1$ 和 $p = 2$ 时定理成立。

**b)** 利用归纳假设证明对于所有 $i \leqslant p$，都有 $dC_{i}A \subset C_{i}dA$（采用习题 8 的记号）。

**c)** 置 $\mathbf{A}^1 = \mathbf{A}$，$\mathbf{A}^{j+1} = \mathbf{C}_i\mathbf{A}^j$，其中 $i \equiv j \mod p$ 且 $1 \leqslant i \leqslant p$。证明当 $j$ 充分大时有 $\mathbf{A}^{j+1} = \mathbf{A}^j$。（对于每个 $a \in \mathcal{M}_l$，令 $n(a) \in \mathbf{N}$ 表示 $a$ 在字典序中的秩，并置 $n(\mathbf{A}) = \sum_{a \in \mathbf{A}} n(a)$。证明 $n(\mathbf{A}^{j+1}) \leqslant n(\mathbf{A}^j)$，且 $n(\mathbf{A}^{j+1}) = n(\mathbf{A}^j)$ 当且仅当 $\mathbf{A}^{j+1} = \mathbf{A}^j$。）

**d)** 证明一般情形下的定理。（称 $A \subset [X_{p}^{l}] \subset M_{l}$ 为极小的，如果 $\operatorname{Card}(dA) \leqslant \operatorname{Card}(dA')$ 对满足 $A' \subset [X_{p}^{l}]$ 且 $\operatorname{Card}(A') = \operatorname{Card}(A)$ 的子集成立。只需证明若 A 是极小的，则 CA 也是极小的。令 A 为极小的。利用 b)，证明 $C_{i}A$ 对所有 $i \leqslant p$ 都是极小的。由 c) 的记号推出 $A^{j}$ 对所有 j 都是极小的。由 c) 推出存在极小的 B，使得 $\operatorname{Card}(B) = \operatorname{Card}(A)$，且 $C_{i}B = B$ 对 $1 \leqslant i \leqslant p$ 成立。在 p = 3 的情形，使用习题 10, c) 得出结论。在 $p \geqslant 4$ 的情形，使用习题 10, b) 推出 $B = CA$。

## 解答

以下在有限变量有限层证明；每个有限单项式集均落在其中。压缩采用习题 9 的含端点初始段，$C_iA$ 同时压缩所有指数切片，包括指数零；否则例如在该变量指数零的切片都不会压缩，b) 的证明失效。

**a)** 一变量每层至多一项。两变量将度数 $\ell$ 层写成指数 $j=0,\ldots,\ell$ 的列。若所选指数集合不是全列，取遗漏的 $j_0$。把选中 $j<j_0$ 送到 $j$（删 $X_1$），把 $j>j_0$ 送到 $j-1$（删 $X_2$），得到向下影的单射。全列下影有 $\ell$ 项。故下影最小值是 $\min(|A|,\ell)$，且由初始段实现。

**b)** 固定变量 $X_i$ 指数 $k$，删去这个因子的公共幂，将切片看作余下 $p-1$ 个变量上的固定度集合 $A_k$。在下影的指数 $k$ 切片中，来源只有 $dA_k$ 与 $A_{k+1}$。压缩后则是 $d(CA_k)$ 与 $CA_{k+1}$，其中 $C$ 现在作用于余下变量。由归纳 $d(CA_k)\subset C(dA_k)$，而后者和 $CA_{k+1}$ 同为初始段，其并的大小是两者大小的最大值，至多 $|dA_k\cup A_{k+1}|$。故压缩后的下影包含于原下影逐片压缩的集合，正是所求。

**c)** 每个指数切片用相同基数的最小元素替代，故所有秩之和不增；任一切片改动就严格下降。秩和为非负整数，因此循环压缩最终稳定。循环遍历所有 $i$，同一个终态必须为每个 $C_i$ 固定。

**d)** 在该有限层取使下影大小最小的集合，b) 表明压缩保持极小，c) 得到同时固定的 $B$。当 $p\ge4$，习题 10(b) 给 $B=CA$。当 $p=3$，用习题 10(c) 的行长。若某行满，则此前各行都满：从 $b(k)=\ell+1-k$ 向前应用严格递降与容量上界。若 $B$ 有 $\mu$ 个满行，则 $|B|\ge\sum_{k=0}^{\mu-1}(\ell+1-k)$。而初始段在 $X_3$ 指数从小到大按整行填充，所以同样基数的初始段至少有 $\mu$ 个满行。按下影公式，它的下影至多为 $|B|-\mu=|dB|$，故亦极小。连同 a)，归纳完成。于是 MC2 成立，习题 9(d) 给相等的另两种表述。

---
