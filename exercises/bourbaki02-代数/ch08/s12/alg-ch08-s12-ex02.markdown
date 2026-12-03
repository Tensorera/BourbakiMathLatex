## 题面

设 $\mathrm{A}$ 是一个为整环的 K-代数，$\mathrm{L}$ 是它的分式域。证明 $\mathrm{L}$ 是一个单 $\mathrm{A} \otimes \mathrm{L}$ -模，但它作为 A-模的根等于 $\mathrm{L}$。

## 解答

令 $(a\otimes \lambda)x=a\lambda x$。$1\otimes L$ 的作用包含所有 $L$ 标量乘法，故 $L$ 作为 $A\otimes_K L$ 模是单的。

若 $A$ 是非域整环，每个极大理想 $\mathfrak m$ 都含某个非零 $a$。$a$ 在单 $A$ 模 $A/\mathfrak m$ 上为零，但在 $L$ 上的乘法是满射，所以任意 $A$ 线性映射 $L\to A/\mathfrak m$ 都为零。由于交换环的单模均是这种形式，$L$ 没有非零单商，所以其 $A$ 模根等于整个 $L$。

若题意包括 $A$ 本身为域，则 $L=A$ 也是单 $A$ 模，其根为零。因此第二个断言需要 $A$ 不是域。

---
