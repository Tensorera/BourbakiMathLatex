## 题面

设 A 与 B 是环，P 是一个可逆 (A,B)-双模。用 $\mathcal{B}_{\mathrm{A}}$（相应地，$B_{B}$）表示 A（相应地，B）的双边理想之集，用 $f: B_{A} \to B_{B}$ 表示命题 6（VIII, 第 105 页）中定义的有序集同构。

a) 设 $\mathfrak{a}$ 是 A 的一个理想。证明环 A/ $\mathfrak{a}$ 与 B/f( $\mathfrak{a}$ ) 是森田等价的。

b) 设 $\mathfrak{a}$ 与 $\mathfrak{a}'$ 是 A 的理想。证明 $f(\mathfrak{aa}') = f(\mathfrak{a})f(\mathfrak{a}')$。

c) 证明 A 的理想 $\mathfrak{a}$ 是幂零的当且仅当 B 的理想 $f(\mathfrak{a})$ 是幂零的。 d) 设 M 是一个 B-模。证明 M 的迹理想（VIII, 第 80 页）是在 $f$ 之下 $\mathrm{P} \otimes_{\mathrm{B}} \mathrm{M}$ 的迹理想的像。

## 解答

令 $Q$ 为逆双模，记 $J=f(I)$。理想对应由 $IP=PJ$ 刻画，并相应有 $JQ=QI$。

**a)** 张量等价 $P\otimes_B-$ 将被 $J$ 零化的 $B$-模送到被 $I$ 零化的 $A$-模，因为 $IP=PJ$。逆等价 $Q\otimes_A-$ 同理。因此原等价限制为 $B/J$-模与 $A/I$-模之间的等价，给出森田等价。

**b)** 若 $J'=f(I')$，则 $(II')P=I(PJ')=P(JJ')$。利用对应的刻画，得 $f(II')=JJ'$。

**c)** b) 给出 $f(I^r)=J^r$，而对应把零理想映到零理想，所以两边幂零等价。

**d)** 令 $X=P\otimes_B M$。等价将全部 $B$-线性映射 $M\to B$ 对应到全部 $A$-线性映射 $X\to P$；后者的像之和因此为 $P\tau_B(M)$，可直接由 $p\otimes m\mapsto p\,h(m)$ 看出。这个和也等于 $\tau_A(X)P$：一方面 $P$ 是有限个 $A$ 的直和的直因子，用坐标分解任意 $X\to P$，其像落在 $\tau_A(X)P$。另一方面，对每个 $g:X\to A$ 与 $p\in P$，映射 $x\mapsto g(x)p$ 是 $X\to P$，所以这个和包含 $\tau_A(X)P$。由 $IP=PJ$ 的刻画即得 $f(\tau_A(X))=\tau_B(M)$。

---
