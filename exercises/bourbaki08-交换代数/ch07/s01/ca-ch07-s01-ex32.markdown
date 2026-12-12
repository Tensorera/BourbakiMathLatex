## 题面

**第 32 题**

设 A 为整环，$(a_{i})_{1 \leqslant i \leqslant n}$ 为 A 中元素的有限族，a 为理想 $\sum_{i} A a_{i}$，R 为 $A^{n}$ 中由元素 $(a_{1}, \ldots, a_{n})$ 生成的子模。证明 A-模 $M = A^{n}/R$ 的挠子模成为 M 的直和因子，当且仅当

$$
\mathfrak {a} (\mathrm{A}: \mathfrak {a}) + (\mathrm{A}: (\mathrm{A}: \mathfrak {a})) = \mathrm{A}.
$$

## 解答

先设向量 $a=(a_1,\ldots,a_n)$ 非零，令 $C=A:\mathfrak a\subset K$。$Aa$ 在 $A^n$ 中的饱和为
$$
N=Ka\cap A^n=Ca,
$$
所以 $M$ 的挠子模为 $N/Aa$，典则等同于 $C/A$。它是直和因子，当且仅当存在一个从 $M$ 到该挠子模的收缩，等价于存在 $A$-线性映射 $A^n\to C/A$，其在 $Ca$ 上由 $x a\mapsto x+A$ 给出。

任意 $A$-线性映射 $A^n\to C/A$ 由标准基的像 $c_i+A$ 决定，其中 $c_i\in C$。对 $x\in C$，因每个 $x a_i\in A$，向量 $x a$ 的像是
$$
x\sum_i a_i c_i+A .
$$
所以它给出所需收缩恰当
$x(1-\sum_i a_i c_i)\in A$ 对所有 $x\in C$ 成立，即
$1-\sum_i a_i c_i\in A:C$。这正等价于 $1\in\mathfrak a C+(A:C)$，而该和是 $A$ 的理想，故等价于题列等式。

若允许全体 $a_i=0$，原断言应另作处理：此时 $M=A^n$ 的挠子模为零，总是直和因子；但等式右侧的条件化为 $A:K=A$，在非域的整环中不成立（实际上 $A:K=0$）。因此一般等价式需要 $a$ 非零。

---
