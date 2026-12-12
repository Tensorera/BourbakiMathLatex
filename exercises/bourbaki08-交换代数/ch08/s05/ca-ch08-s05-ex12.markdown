## 题面

**第 12 题**

设 A 为一个环，a 为 A 的有限生成理想。

**a)** 证明若 A 存在理想 b 使得 a = a·b，则存在 $b \in b$ 使得 $(1 - b)a = (0)$。

**b)** 证明若 $a^{2} = a$，则存在元素 $a \in a$ 使得 $a^{2} = a$ 且 a = Aa。

**c)** 假设 a 是极大理想，且 A-模 $a/a^{2}$ 可由 n 个元素生成。证明理想 a 可由 $n + 1$ 个元素生成。（取 a 中的元素 $x_{1}, \ldots, x_{n}$，它们在 $a/a^{2}$ 中的像生成后者。记 x 为由 $\{x_{1}, \ldots, x_{n}\}$ 生成的 A 的理想；注意在 A/x 中有 $(\mathfrak{a}/\mathfrak{x})^{2} = (\mathfrak{a}/\mathfrak{x})$。）

## 解答

**(a)** 取 $\mathfrak a$ 的有限生成元 $x_1,\ldots,x_r$。条件 $\mathfrak a=\mathfrak b\mathfrak a$ 允许写 $x_i=\sum_j b_{ij}x_j$，其中 $b_{ij}\in\mathfrak b$。对矩阵 $I-(b_{ij})$ 应用伴随矩阵，得其行列式零化每个 $x_i$。此行列式模 $\mathfrak b$ 同余于 $1$，故形如 $1-b$，$b\in\mathfrak b$，所求成立。

**(b)** 取 $\mathfrak b=\mathfrak a$，得 $a\in\mathfrak a$ 且 $(1-a)\mathfrak a=0$。特别地 $a^2=a$，且每个 $x\in\mathfrak a$ 满足 $x=ax$，故 $\mathfrak a=Aa$。

**(c)** 用 $x_1,\ldots,x_n\in\mathfrak a$ 提升 $\mathfrak a/\mathfrak a^2$ 的生成元，设 $\mathfrak x=(x_1,\ldots,x_n)$。则 $\mathfrak a=\mathfrak x+\mathfrak a^2$，故 $\mathfrak a/\mathfrak x$ 是 $A/\mathfrak x$ 中的有限生成幂等理想。由 (b) 它由单个幂等元生成。提升这个生成元到 $\mathfrak a$ 并和 $x_i$ 合并，得到至多 $n+1$ 个生成元。

---
