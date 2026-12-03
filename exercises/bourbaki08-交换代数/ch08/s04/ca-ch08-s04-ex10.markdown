## 题面

**第 10 题**

采用前两道习题的记号。令 $l \in \mathbf{N}$ 且 $\mathbf{A} \subset \mathcal{M}_l$。对于每一对 $(i, d)$，置

$\mathrm{A}_{(i;d)} = \{m \in \mathrm{A} | m \text{能被} \mathrm{X}_i^d \text{整除且不能被} \mathrm{X}_i^{d+1}\}$

并记 $C_{(i;d)}A$ 为 $\operatorname{Card}(A_{(i;d)})$ 中按字典序排列的前 $(\mathcal{M}_{l})_{(i;d)}$ 个元素所成的集合（按字典序）。置 $C_{i}A = \bigcup C_{(i;d)}A$。

**a)** 对于每个 $m \in \mathcal{M}_{l}$，若存在，记 $\pi(m)$ 为 $\mathcal{M}_{l}$ 中 $m$ 的逆字典序前驱（即 $m \neq X_{1}^{l}$）。令 $i$ 为满足 $1 < i$ 的整数，令 $a_{i}$ 为严格正整数。证明有

$$
\begin{array}{c} \pi (X _ {i} ^ {a _ {i}} \dots X _ {p} ^ {a _ {p}}) = X _ {i - 1} X _ {i} ^ {a _ {i} - 1} \dots X _ {p} ^ {a _ {p}} \\ \pi (X _ {1} ^ {a _ {1}} X _ {i} ^ {a _ {i}} \dots X _ {p} ^ {a _ {p}}) = X _ {i - 1} ^ {a _ {i - 1} + 1} X _ {i} ^ {a _ {i} - 1} \dots X _ {p} ^ {a _ {p}}. \end{array}
$$

**b)** 令 $\mathbf{A} \subset \mathcal{M}_l$，且 $p \geqslant 4$，使 $\mathbf{A} \subset [\mathbf{X}_p^l]$（即 $\mathbf{A}$ 中的单项式只涉及变量 $\mathbf{X}_j$，$1 \leqslant j \leqslant p$）。假设对每个整数 $i$ 满足 $1 \leqslant i \leqslant p$，都有 $\mathbf{A} = \mathbf{C}_i\mathbf{A}$。证明 $\mathbf{A} = \mathbf{CA}$（采用习题 9, d) 的记号）。

**c)** 令 $\mathbf{A} \subset \mathcal{M}_l$，满足 $\mathbf{A} \subset [\mathbf{X}_3^l]$，且 $\mathbf{A} = \mathbf{C}_i\mathbf{A}$ 对 $i = 1, 2, 3$ 成立。置 $\mathbf{A} = \bigcup_{k=0} \mathbf{B}_k\mathbf{X}_3^{k}$，其中 $\mathbf{B}_k \subset [\mathbf{X}_2^{l-k}]$，且 $b(k) = \text{Card}(\mathbf{B}_k)$。证明 $\mathbf{B}_k$ 是 $\mathcal{M}_{l-k}$ 的初始段，并且 $0 \leqslant b(0) \leqslant l + 1$，有 $b(k+1) < b(k)$（当 $b(k) \neq 0$ 时），且 $k \mapsto b(k)$ 是递减的。考察该断言的逆命题。令 $\mu$ 为整数 $k$ 的个数，其中 $b(k) = l + 1 - k$。证明 $\text{Card}(d\mathbf{A}) = (\text{Card}(\mathbf{A})) - \mu$。

## 解答

---
