## 题面

设 I 是交换环 A 的理想的半格序幺半群（习题 24）。要使有限同余式组 $x \equiv a_i(a_i)$ 只要其中任意两个有公共解便有解（也就是说，只要

$$
a _ {i} \equiv a _ {j} (\mathfrak {a} _ {i} + \mathfrak {a} _ {j})
$$

对每对指标 $i, j)$ 成立），其必要且充分条件是每个合成律

$$
(a, b) \mapsto a \cap b, (a, b) \mapsto a + b,
$$

在 I 中对另一个合成律是分配的（«中国剩余定理»）。可按如下步骤进行：

a) 如果 $(\mathfrak{a}_1 \cap \mathfrak{a}_2) + (\mathfrak{a}_1 \cap \mathfrak{a}_3) = \mathfrak{a}_1 \cap (\mathfrak{a}_2 + \mathfrak{a}_3)$ ，并且三个同余式 $x \equiv a_i(\mathfrak{a}_i)$ ( $i = 1, 2, 3$ ) 中任意两个都有公共解，则这三个同余式有公共解（设 $x_{12}$ 是 $x \equiv a_1(\mathfrak{a}_1)$ 与 $x \equiv a_2(\mathfrak{a}_2)$ 的一个公共解，且设 $x_{13}$ 是 $x \equiv a_1(\mathfrak{a}_i)$ 与 $x \equiv a_3(\mathfrak{a}_3)$ 的一个公共解；证明同余式 $x \equiv x_{12}(\mathfrak{a}_1 \cap \mathfrak{a}_2)$ 与 $x \equiv x_{13}(\mathfrak{a}_1 \cap \mathfrak{a}_3)$ 有公共解）。

b) 如果任意由三个同余式组成的组，只要其中任意两个有公共解，便有公共解，证明下列分配律成立

$$
\mathfrak {a} + (\mathfrak {b} \cap \mathfrak {c}) = (\mathfrak {a} + \mathfrak {b}) \cap (\mathfrak {a} + \mathfrak {c}), \quad \text { and } \quad \mathfrak {a} \cap (\mathfrak {b} + \mathfrak {c}) = (\mathfrak {a} \cap \mathfrak {b}) + (\mathfrak {a} \cap \mathfrak {c}).
$$

（对于第一个，注意对所有 $x \in (\mathfrak{a} + \mathfrak{b}) \cap (\mathfrak{a} + \mathfrak{c})$ 存在 $y \in \mathfrak{b} \cap \mathfrak{c}$ 使得 $y \equiv x(\mathfrak{a})$ ；对于第二个，注意对所有 $x \in \mathfrak{a} \cap (\mathfrak{b} + \mathfrak{c})$ 存在 $y \in \mathfrak{a} \cap \mathfrak{b}$ 使得 $y \equiv x(\mathfrak{c})$ 。）注意由 $a)$ 与 $b)$ ，第二个分配律蕴含第一个（参见集合论，III，第 217 页，习题 16）。

c) 对所考虑的同余式个数作归纳，用与 a) 类似的论证证明«中国剩余定理»。

d) \* 主理想整环情形的翻译。 \*

## 解答

两个同余式 $x\equiv u\pmod{\mathfrak a}$、$x\equiv v\pmod{\mathfrak b}$ 可同解，恰当且仅当 $u-v\in\mathfrak a+\mathfrak b$，这是把 $u-v$ 写成两个理想中的元素之和。

**a)** 取题设的 $x_{12},x_{13}$。因二者都同余于 $a_1$ 模 $\mathfrak a_1$，其差在 $\mathfrak a_1$ 中；因为原来的第二、第三式相容，同一个差也在 $\mathfrak a_2+\mathfrak a_3$ 中。用假设的分配律可知差属于 $(\mathfrak a_1\cap\mathfrak a_2)+(\mathfrak a_1\cap\mathfrak a_3)$，故提示中的两个同余式有公共解，且它满足原三式。

**b)** 若 $t\in(\mathfrak a+\mathfrak b)\cap(\mathfrak a+\mathfrak c)$，则三个同余 $x\equiv t\pmod{\mathfrak a}$、$x\equiv0\pmod{\mathfrak b}$ 和 $x\equiv0\pmod{\mathfrak c}$ 成对相容。公共解属于 $\mathfrak b\cap\mathfrak c$ 且模 $\mathfrak a$ 同余于 $t$，给出第一个分配律的非显然包含。

若 $t\in\mathfrak a\cap(\mathfrak b+\mathfrak c)$，则 $x\equiv0\pmod{\mathfrak a}$、$x\equiv0\pmod{\mathfrak b}$ 和 $x\equiv t\pmod{\mathfrak c}$ 成对相容，公共解在 $\mathfrak a\cap\mathfrak b$ 中且与 $t$ 的差在 $\mathfrak a\cap\mathfrak c$ 中，给出第二个分配律的非显然包含。两个反向包含总成立。结合 a) 可知第二个分配律蕴含第一个。

**c)** 假设两分配律。前 $n-1$ 式由归纳有解 $x_0$，其全体解为 $x_0+\bigcap_{i<n}\mathfrak a_i$。成对相容意味着 $x_0-a_n\in\mathfrak a_i+\mathfrak a_n$ 对所有 $i<n$ 成立。由分配律，$x_0-a_n\in(\bigcap_{i<n}\mathfrak a_i)+\mathfrak a_n$，所以最后一个同余和前 $n-1$ 个的合并同余有公共解。归纳完成，必要性见 b)。

**d)** 在主理想整环里，$(b)+(c)=(\gcd(b,c))$，$(b)\cap(c)=(\operatorname{lcm}(b,c))$。对非零元素可按每个素元的指数将两运算分别写作最小值与最大值，故相互分配；零理想按包含关系亦满足这两律。因此 $x\equiv a_i\pmod{b_i}$ 有公共解，当且仅当 $\gcd(b_i,b_j)$ 整除 $a_i-a_j$ 对每对 $i,j$ 成立。有解时全体解为一个模 $\operatorname{lcm}_i b_i$ 的同余类，其中零模数表示精确等式。

---
