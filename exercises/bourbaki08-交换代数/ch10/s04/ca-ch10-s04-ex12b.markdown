## 题面

**第 12 题**

设 A 为环，$(x_{1},\ldots,x_{n})$ 为 A 中元素的一个族，生成理想 I。若族 $(x_{1},\ldots,x_{n})$ 的诸 $x_{i}$ 在 I/I $^{2}$ 中的类构成该 A/l-模的一个基，则称该族是 A-无关的。

**a)** 每个对 A 的完全割族都是 A-无关的。

**b)** 设 $(x_{1},\ldots,x_{n})$ 为一个 A-无关族，且 $x_{1}=x_{1}^{\prime}x_{1}^{\prime\prime}$。证明族 $(x_{1}^{\prime},\ldots,x_{n})$ 与 $(x_{1}^{\prime\prime},\ldots,x_{n})$ 都是 A-无关的，并且有

$$
\lg_ {\mathrm{A}} \left(\mathrm{A} / \left(x _ {1}, \dots , x _ {n}\right)\right) = \lg_ {\mathrm{A}} \left(\mathrm{A} / \left(x _ {1} ^ {\prime}, \dots , x _ {n}\right)\right) + \lg_ {\mathrm{A}} \left(\mathrm{A} / \left(x _ {1} ^ {\prime \prime}, \dots , x _ {n}\right)\right)
$$

（注意商 $(x_{1}^{\prime},\ldots,x_{n})/(x_{1},\ldots,x_{n})$ 同构于 $A/(x_{1}^{\prime\prime},\ldots,x_{n})$）。

## 解答

对生成族的独立性可用如下关系判据：对任一精确关系 $\sum a_i x_i=0$，所有 $a_i$ 均在 $I$ 中。这与 $I/I^2$ 中类的独立性等价，因为一个落入 $I^2$ 的线性组合可以先减去各系数在 $I$ 中的表示，再得到精确关系。

**a)** 完全割族的 Koszul 同调在正次为零，故一次关系由 Koszul 的二次边界生成。每个这样的边界的各系数都在 $I$，用判据即证。

**b)** 记 $J=(x_2,\ldots,x_n)$。若 $a x_1'+\sum_{i>1}b_i x_i=0$，先乘 $x_1''$，由原独立性得 $a\in I$。写 $a=cx_1+\sum d_i x_i$，代回原关系，再用一次原独立性得 $b_i+d_i x_1'\in I$。因此所有系数都在 $(x_1',J)$，给新族独立性；交换两因子也成立。再在 $A/J$ 中计算，独立性给 $\operatorname{Ann}(\bar x_1)\subset(\bar x_1)$，故 $\operatorname{Ann}(\bar x_1')\subset(\bar x_1'')$。于是 $((\bar x_1):\bar x_1')=(\bar x_1'')$，从而乘 $\bar x_1'$ 将 $A/(x_1'',J)$ 同构到 $(x_1',J)/(x_1,J)$。取对应短正合列的长度即给公式。

---
