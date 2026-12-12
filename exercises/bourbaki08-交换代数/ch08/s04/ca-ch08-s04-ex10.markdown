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

**a)** 若 $m\ne X_1^\ell$，令 $i>1$ 为其中最小的非 $1$ 指标，写 $m=X_1^h X_i^{a_i}\cdots X_p^{a_p}$。要找紧邻前驱，保持所有大于 $i$ 的指数，令第 $i$ 指数减一，再把余下的 $h+1$ 个因子全部放在 $X_{i-1}$（这是所允许的最大较低指标）。任何从更高指标开始减小的单项式更小；在第 $i$ 项不变时，原来的低部全在 $X_1$ 上已经最小。因此
$$
\pi(m)=X_{i-1}^{h+1}X_i^{a_i-1}\cdots X_p^{a_p}.
$$
$h=0$ 给第一式。题面第二式的幂应为 $a_1+1$；按 $a_{i-1}+1$ 在 $i>2$ 时会丢掉总次数。

**b)** 每个前驱在 a) 中至多改动三个变量的指数，即 $1,i-1,i$。若 $p\ge4$，总有另一指标 $j\le p$ 的指数未动。对 $m\in A$，它的前驱和它在固定该指数的同一切片中；$A=C_jA$ 说明切片为初始段，故前驱也在 $A$。反复取前驱，得 $A$ 就是整层的初始段。此处含端点的记号同习题 9。

**c)** 固定 $X_3$ 的指数做压缩，说明
$B_k=\{X_1^{\ell-k-j}X_2^j:0\le j<b(k)\}$。
若 $b(k+1)>0$，取最后的 $j=b(k+1)-1$；在固定 $X_1$ 指数的切片中，把一个 $X_3$ 改为 $X_2$ 得更小元，故 $B_k$ 包含指数 $j+1$，给 $b(k)\ge b(k+1)+1$。若 $b(k+1)=0$，所求递减性质显然。特别地 $b(0)\le\ell+1$。逆命题也成立，只要各行满足本来就需要的边界 $0\le b(k)\le\ell-k+1$：固定 $X_3$ 的切片由构造初始；固定 $X_2$ 时减少 $X_3$ 次数而保持 $j$，单调性保证仍在；固定 $X_1$ 时把 $X_3$ 次数从 $k$ 降到 $k'<k$，则 $X_2$ 指数增 $k-k'$，严格递降性给 $b(k')\ge b(k)+k-k'$（原行非空），仍在较低行。所以三类切片均初始。

下影在固定 $X_3$ 次数 $k$ 的贡献是二变量下影 $d B_k$ 与 $B_{k+1}$ 的并。前者初始，大小为 $\min(b(k),\ell-k)$，且包含后者，由上面严格递降性质。故总量 $\sum_k\min(b(k),\ell-k)=|A|-\mu$，其中每个满行 $b(k)=\ell+1-k$ 恰减一。

---
