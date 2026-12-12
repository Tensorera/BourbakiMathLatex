## 题面

**第 19 题**

设 A 为诺特环，q 为 A 的一个理想，且 A/q 具有有限长度，q 包含于 A 的根基中。证明有

$$
e _ {\mathfrak {q}} (\mathrm{A}) = e _ {\overline {{\mathfrak {q}}}} (\mathrm{A}).
$$

## 解答

令 $b=\overline q$。Noether 性使 $b$ 有限生成，由习题 9，存在 $s$ 使 $b^{n+s}=q^n b^s$ 对所有 $n\ge0$ 成立。因此
$$
b^{n+s}\subseteq q^n\subseteq b^n,\qquad
\ell(A/b^n)\le\ell(A/q^n)\le\ell(A/b^{n+s}).
$$
各长度有限，因为 $q^n$ 的相邻过滤商是有限 $A/q$-模，且 $b^n\supseteq q^n$。$q,b$ 根相同，皆在 Jacobson 根内；Hilbert–Samuel 多项式的次数相同，平移 $n\mapsto n+s$ 不改首项，所以夹逼给两重数相等。对非局部的有限支持情形也可在各相关极大理想逐点应用，再相加。

---
