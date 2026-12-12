## 题面

**第 8 题**

证明多项式环 A[X] 是忠实平坦的 A-模，对 A 的每个极大理想 m 都有 dim(A[X]/mA[X]) = 1，并由前一习题推出满足条件 (PM) 的环同态 $\rho: A \to B$ 的存在性，使得 $\dim(B) > \dim(A) + \inf_{\mathfrak{m}\in S}\dim(B/\mathfrak{m}B)$（其中 S 是 A 的极大理想集合）。

## 解答

$A[X]$ 以 $1,X,X^2,\ldots$ 为 $A$-模的基，故平坦且包含 $A$ 为直和项，所以忠实平坦。取 $A[X]$ 自身为见证模，得到 $A\to A[X]$ 满足 (PM)。对每个极大理想 $\mathfrak m$，有
\[
A[X]/\mathfrak m A[X]\simeq (A/\mathfrak m)[X],
\]
维数一。由第 7 题取 $\dim A=1$ 且 $\dim A[X]=3$ 的例子，令 $B=A[X]$，便有 $\dim B=3>1+1=\dim A+\inf_{\mathfrak m}\dim(B/\mathfrak m B)$。

---
