## 题面

用 A（相应地 a）表示形如 $\mathrm{P}/(\mathrm{X}^{2}+1)^{n}$ 的有理分式组成的集合，其中 n 是整数 $\geqslant0$，$P\in \mathbf{Q}[X]$ 是次数 $\leqslant2n$（相应地 $\leqslant2n-1$）的多项式。a) 证明 A 是体 $\mathbf{Q}(X)$ 的一个子环，且 a 是环 A 的一个理想。b) A-模 $a\oplus a$ 与 $A\oplus A$ 同构。A-模 a 是投射的且有限生成的，但不同构于 A。

c) 存在 $\mathbf{K}$，它是体 $\mathbf{Q}$ 的一个二次扩张，使得 $\mathrm{A}_{(\mathrm{K})}$ -模 $\mathfrak{a}_{(\mathrm{K})}$ 与 $\mathrm{A}_{(\mathrm{K})}$ 同构。

## 解答

令 $a=(X^2+1)^{-1}$、$b=X(X^2+1)^{-1}$，则 $a^2+b^2=a$。

**a)** 同分母相加及相乘可知 $A$ 是子环。题中的次数条件正表示分式在无穷远点正则，而 $\mathfrak a$ 要求它在那里为零，故 $\mathfrak a$ 是理想。更具体地，$X^{2j}/(X^2+1)^n=(1-a)^j a^{n-j}$，$X^{2j+1}/(X^2+1)^n=b(1-a)^j a^{n-j-1}$，所以 $A=\mathbb Q[a,b]$ 且 $\mathfrak a=(a,b)$。

**b)** $\mathfrak a^2=aA$，因为 $a^2,ab,b^2$ 都是 $a$ 的倍数且 $a=a^2+b^2$。矩阵 $U=\begin{pmatrix}a&b\\b&-a\end{pmatrix}$ 把 $A^2$ 送入 $\mathfrak a\oplus\mathfrak a$，而 $a^{-1}U$ 把后者送入 $A^2$，因为所有乘积在 $aA$ 中。由 $U^2=aI$，两个映射互逆。因此 $\mathfrak a$ 是有限生成投射模。

若 $\mathfrak a$ 与 $A$ 同构，则 $\mathfrak a=rA$。无穷远处 $\mathfrak a$ 的最小消失阶为 $1$（由 $b$ 达到），所以 $r$ 的消失阶为 $1$。对任意不同于 $X^2+1$ 的不可约多项式 $P$，$A$ 中元素的 $P$ 赋值非负，且 $r$ 整除 $a$，所以 $r$ 的 $P$ 赋值为零。于是 $r=c(X^2+1)^j$（$c\in\mathbb Q^\times$、$j\in\mathbb Z$），其无穷远消失阶为偶数，矛盾。

**c)** 取 $K=\mathbb Q(i)$。扩张后的环和理想仍是允许同类分母和次数条件的 $K$-系数分式（用 $1,i$ 展开系数）。理想由 $(X-i)^{-1}=(X+i)/(X^2+1)$ 生成：它属于理想，而任一在无穷远消失的允许分式乘 $X-i$ 仍在扩张后的环中。因此 $\mathfrak a_{(K)}\simeq A_{(K)}$。

---
