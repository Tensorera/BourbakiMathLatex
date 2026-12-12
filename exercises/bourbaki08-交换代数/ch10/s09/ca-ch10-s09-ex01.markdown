## 题面

**第 1 题**

设 A 为局部 Macaulay 环。

**a)** 假设 A 具有对偶化模 $\Omega$；赋予 A-模 $\mathrm{A} \oplus \Omega$ 一个 A-代数结构，使 $\Omega$ 成为平方为零的理想。证明 $\mathrm{A} \oplus \Omega$ 是 Gorenstein 环（利用极大正则序列化为 A 为 Artin 环的情形；注意 $\mathrm{A} \oplus \Omega$ 的底座与 A-模 $\Omega$ 的底座等同）。

**b)** 由此推出，为使 A 具有对偶化模，必须且只需存在一个 Gorenstein 环 B 以及从 B 到 A 的满同态。

## 解答

**a)** 令 $B=A\ltimes\Omega$，乘法为 $(a,u)(b,v)=(ab,av+bu)$。它有限于 $A$，是局部环，且平方零理想 $\Omega$ 的商为 $A$，故维数与 $A$ 相同。$A$ 的参数序列在 $A$ 与极大 Cohen–Macaulay 模 $\Omega$ 上均正则，在 $B$ 上也正则。逐次取商后得到 $(A/(\mathbf x))\ltimes(\Omega/\mathbf x\Omega)$，后一个模是 Artin 环 $A/(\mathbf x)$ 的对偶化模。由正则元的 Gorenstein 判据，只须处理 Artin 情形。

在该情形，若 $(a,u)$ 属于底座，则它乘所有 $(0,v)$ 为零，故 $a\Omega=0$。对偶化模忠实，所以 $a=0$。余下的条件正是 $\mathfrak m_Au=0$，故底座是一维的。Artin 局部环的底座判据说明 $B$ 是 Gorenstein 环。

**b)** 必要性由 a) 的投影 $B\twoheadrightarrow A$ 给出。反过来，将 $B$ 局部化于 $\mathfrak m_A$ 的逆像，仍有满射且 $B$ 仍 Gorenstein。记 $c=\dim B-\dim A$。因为 $A$ 是 Cohen–Macaulay 环，$\operatorname{Ext}_B^c(A,B)$ 是 $A$ 的对偶化模，这是本节关于 Cohen–Macaulay 商的换环公式。

---
