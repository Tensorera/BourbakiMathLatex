## 题面

**第 6 题**

令 $k$ 为域，A 为形式幂级数环 $k[[X_1, X_2]]$。考察 A 的理想 $\mathfrak{n}$，它包含 A 的极大理想 $\mathfrak{m}$ 的某个幂；以及由 $(X_1 - X_2)\mathfrak{n}$ 生成的理想 I。令 M 为 A/I-模。证明序列 $(X_1)$ 对 M 是正则的，但不是对 M 完全正则的。

## 解答

法文原文要求 $X_1$ 为割元素（sécant），即只要求商使维数下降一。设 $\mathfrak n$ 为真理想（因此是 $\mathfrak m$-准素）。令 $f=X_1-X_2$；因 $\sqrt{(f)\mathfrak n}=(f)$，有 $\dim M=1$。而
$$
M/X_1 M=k[[X_2]]/\bigl(X_2\,\overline{\mathfrak n}\bigr)
$$
为非零有限长度模，因为 $\overline{\mathfrak n}$ 包含 $X_2$ 的某个幂。故 $X_1$ 确使维数降一。

另一方面乘 $f$ 把 $A/\mathfrak n$ 嵌入 $M$ 成为非零有限长度子模；它被 $X_1$ 的某个幂杀掉，取最后一个非零像得 $0:_M X_1\ne0$。所以它不是完全割元素，也不是通常意义下的正则元。若允许 $\mathfrak n=A$，则 $M=k[[X_1]]$，其上 $X_1$ 反而完全割，故原反例须取真 $\mathfrak n$。

---
