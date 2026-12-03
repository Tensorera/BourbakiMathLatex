## 题面

**第 11 题** ¶

我们拟证明习题 9, d) 的断言 MC1、MC2、MC3（Macaulay 定理）。令 $l \in \mathbf{N}$、$\mathbf{A} \subset \mathcal{M}_l$，并令 $p$ 为使 $\mathbf{A} \subset [\mathbf{X}_p^l]$ 的最小整数。我们将对 $p$ 作归纳来证明 MC2。

**a)** 证明 $p = 1$ 和 $p = 2$ 时定理成立。

**b)** 利用归纳假设证明对于所有 $i \leqslant p$，都有 $dC_{i}A \subset C_{i}dA$（采用习题 8 的记号）。

**c)** 置 $\mathbf{A}^1 = \mathbf{A}$，$\mathbf{A}^{j+1} = \mathbf{C}_i\mathbf{A}^j$，其中 $i \equiv j \mod p$ 且 $1 \leqslant i \leqslant p$。证明当 $j$ 充分大时有 $\mathbf{A}^{j+1} = \mathbf{A}^j$。（对于每个 $a \in \mathcal{M}_l$，令 $n(a) \in \mathbf{N}$ 表示 $a$ 在字典序中的秩，并置 $n(\mathbf{A}) = \sum_{a \in \mathbf{A}} n(a)$。证明 $n(\mathbf{A}^{j+1}) \leqslant n(\mathbf{A}^j)$，且 $n(\mathbf{A}^{j+1}) = n(\mathbf{A}^j)$ 当且仅当 $\mathbf{A}^{j+1} = \mathbf{A}^j$。）

**d)** 证明一般情形下的定理。（称 $A \subset [X_{p}^{l}] \subset M_{l}$ 为极小的，如果 $\operatorname{Card}(dA) \leqslant \operatorname{Card}(dA')$ 对满足 $A' \subset [X_{p}^{l}]$ 且 $\operatorname{Card}(A') = \operatorname{Card}(A)$ 的子集成立。只需证明若 A 是极小的，则 CA 也是极小的。令 A 为极小的。利用 b)，证明 $C_{i}A$ 对所有 $i \leqslant p$ 都是极小的。由 c) 的记号推出 $A^{j}$ 对所有 j 都是极小的。由 c) 推出存在极小的 B，使得 $\operatorname{Card}(B) = \operatorname{Card}(A)$，且 $C_{i}B = B$ 对 $1 \leqslant i \leqslant p$ 成立。在 p = 3 的情形，使用习题 10, c) 得出结论。在 $p \geqslant 4$ 的情形，使用习题 10, b) 推出 $B = CA$。

## 解答

---
