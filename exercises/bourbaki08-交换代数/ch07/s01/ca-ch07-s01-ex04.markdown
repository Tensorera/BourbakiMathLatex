## 题面

**第 4 题**

设 A 是完全整闭整环，m 是 A 的一个极大理想。证明：或者 m 可逆，或者 m 不是除性的且 A: m = A。（注意，若 m 不可逆，则必有 m. $(\mathbf{A}:\mathfrak{m})^{k} = \mathfrak{m}$ 对每个整数 k > 0 成立。）

## 解答

先令 $\mathfrak m\ne0$。$\mathfrak m(A:\mathfrak m)$ 是包含 $\mathfrak m$ 的整理想。若它等于 $A$，则 $\mathfrak m$ 可逆。否则由极大性，它等于 $\mathfrak m$，并因此有
$\mathfrak m(A:\mathfrak m)^k=\mathfrak m$ 对每个 $k\ge1$。取 $0\ne a\in\mathfrak m$，则每个 $x\in A:\mathfrak m$ 满足 $ax^k\in A$ 对所有 $k$。由完全整闭性，$x\in A$，故 $A:\mathfrak m=A$。于是 $\mathfrak m$ 的除性包 $A:(A:\mathfrak m)=A$，故 $\mathfrak m$ 非除性。若 $A$ 为域且 $\mathfrak m=0$，同样有 $A:0=A$，而零理想不属于非零分式除性理想的集合。

---
