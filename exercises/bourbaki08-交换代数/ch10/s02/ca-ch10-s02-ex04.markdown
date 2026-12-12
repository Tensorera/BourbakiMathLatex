## 题面

**第 4 题**

设 A 为局部环，p 为 A 的一个素理想。用 B 表示分式环 $A[Z][S^{-1}]$ ，其中 S 是形如 $Z + a$ 的元素（在 A[Z]中）组成的集合（$a \in \mathfrak{m}_{A} - \mathfrak{p}$ ）。用 z 表示 B 中的元素 Z/1。

**a)** 证明 $\mathrm{B} / (z)$ 同构于 $\mathbf{A}_{\mathfrak{p}}$ ，且 $\mathrm{B} / (z - 1)$ 同构于 $\mathbf{A}$ 。

**b)** 以下假设环 A 是整的且 Noether 的，并假设 p 由 A 的一个非零元素 p 生成。设 C 为环 B[T]/(z(pT-1))；若 A 是 Macaulay 环，则 C 也是。证明 Spec C 有两个不可约分支 $X_{1}$ 与 $X_{2}$ ，它们相交于一个闭点 x，使得 $\text{codim}(\{x\}, X_{1}) = \text{codim}(\{x\}, X_{2}) = 1$ ，$\text{dim}(X_{1}) = 2$ 且 $\text{dim}(X_{2}) \geqslant \text{dim}(A_{\mathfrak{p}})$ 。对每个整数 n，给出一个满足 $\text{dim}(A_{\mathfrak{p}}) = n$ 的例子。

## 解答

**a)** 模 $z$ 后，需倒置的元素成为 $\mathfrak m_A\setminus\mathfrak p$。其余 $A\setminus\mathfrak p$ 中的元素原已为单位，所以商为 $A_{\mathfrak p}$。模 $z-1$ 后，倒置的像为 $1+a$，都是单位，故商为 $A$。

**b)** $B[T]$ 是整环，若 $A$ Macaulay，则它作为多项式局部化也是 Macaulay，且非零元 $z(pT-1)$ 的商仍是 Macaulay。两个因子分别给素理想：商分别为 $A_{\mathfrak p}[T]$ 和 $B[1/p]$，互不包含，故恰有这两个不可约分支。交的坐标环为 $A_{\mathfrak p}[1/p]$。由于非零主素理想 $\mathfrak p=(p)$ 的高度为一，这个商是分式域，故交是单个闭点。在两个分支中此点分别由非零主素理想 $(pT-1)$、$(z)$ 定义，故都高一。$\dim A_{\mathfrak p}[T]=2$。

法文原页 AC X.154 的后两处是普通斜体 $p$，写作 $A_p=A[1/p]$。第二分支模 $z-1$ 给 $A[1/p]$，所以 $\dim X_2\ge\dim A[1/p]$。取 $A=k[p,x_1,\ldots,x_n]_{(p,x_1,\ldots,x_n)}$，则 $(x_1,\ldots,x_n)$ 不含 $p$ 且高 $n$，而任何不含 $p$ 的素都不是 $A$ 的极大理想，故 $\dim A[1/p]=n$。若按整理题面将最后一个下标读成素理想 $\mathfrak p$，其维数恒为一，无法得到任意 $n$。

---
