## 题面

**第 8 题**

设 A 为一个环，n 为满足 n ≥ 1 的整数。证明下列条件等价：

**(i)** 有 dh(A) ≤ n。

**(ii)** 对每个循环 A-模 M，都有 $\mathrm{dp}_{\mathbf{A}}(\mathbf{M}) \leqslant n$。

**(iii)** 对 A 的每个理想 I，都有 $\mathrm{dp}_{\mathbf{A}}(\mathbf{I}) \leqslant n - 1$。

(使用 A, X, p.138, 命题 4 证明等价性 (i) $\Leftrightarrow$ (ii)，并使用 A, X, p.93, 命题 11 证明 (i) $\Leftrightarrow$ (iii)。)

## 解答

(i) 显然推出 (ii)。反向，给任意 $A$-模 $N$ 作内射分解，令 $Q$ 为第 $n$ 个余合冲模。对每个左理想 $I$，维数移位和 (ii) 给出
$$
\operatorname{Ext}^1_A(A/I,Q)=\operatorname{Ext}^{n+1}_A(A/I,N)=0.
$$
由 Baer 判据 $Q$ 内射，因此每个 $N$ 的内射维数至多 $n$，等价于 (i)。

另一方面，对正合列 $0\to I\to A\to A/I\to0$ 用 $A$ 投射，得到对任意 $N$
$$
\operatorname{Ext}^{n+1}_A(A/I,N)\simeq\operatorname{Ext}^{n}_A(I,N)
\qquad(n\ge1).
$$
循环模均形如 $A/I$，故 (ii) 等价于 (iii)。交换情形左理想就是通常的理想。

---
