## 题面

a) 设 A 是一个环，其商环 $\mathrm{A} / \Re (\mathrm{A})$ 是半单的。证明对每个 A-模 M，我们有 $\Re (\mathrm{M}) = \Re (\mathrm{A})\mathrm{M}$（注意 $\mathrm{M} / \Re (\mathrm{A})\mathrm{M}$ 是一个 $\mathrm{A} / \Re (\mathrm{A})$-模）。

b) 由此给出一个环 A 和一个 A-模的族 $(\mathrm{V}_{i})_{i\in\mathrm{I}}$ 的例子，使得 $\Re\big(\prod\mathrm{M}_{i}\big)\neq\prod\Re(\mathrm{M}_{i})$（对一个根不是有限生成的环利用 a)）。

## 解答

**a)** 记 $J=\Re(A)$。每个单模被 $J$ 零化，故 $JM$ 包含于 $M$ 的每个极大子模，因而包含于 $\Re(M)$。另一方面 $M/JM$ 是半单环 $A/J$ 上的模，故半单，根为零。其极大子模的逆像已使 $\Re(M)\subset JM$。所以相等。

**b)** 取域 $K$ 与无限维 $K$-空间 $W$，令 $A=K\oplus W$ 为平方零扩张（$W^2=0$）。$J=W$，$A/J=K$，故 a) 适用。取每个 $M_i=A$，并选一族线性无关元 $w_i\in W$。向量 $(w_i)_i$ 属于 $\prod_i JM_i$，但 $J\prod_i A$ 中任一元素的全部坐标都落在 $W$ 的同一个有限维子空间，因为它是有限个 $W$ 中标量乘向量的和，且 $W^2=0$。所以 $(w_i)_i\notin J\prod_i A$，由 a) 得到所需严格不等。

---
