## 题面

**a)** 设 B 是 E（一个 Hausdorff 拓扑向量空间）中一个非空的闭凸子集，X 是 E 中一个非空的紧集。证明：若 A 是 E 的一个子集，使 $A + X \subset B + X$，则 $A \subset B$（若 $a \in A$，考察 X 的点列 $(x_{n})$，它由关系 $a + x_{n} = b_{n} + x_{n+1}$（其中 $b_{n} \in B$）归纳地定义）。由此推出，若 A、B 是 E 的两个非空子集，则利用 E 中的距离与 GT, IX, § 2, 习题 6 的程序，证明 $A + X = B + X$ 蕴含关系 A = B。

**b)** 设 E 是一个赋范空间，$\sigma$ 是利用 E 中的距离以及 TG, IX, 第 91 页, 习题 6 的程序，在 E 的非空闭子集所成之集 $\mathfrak{F}(E)$ 上定义的距离函数。证明：若 A、B、C 是 E 中三个非空紧凸集，则 $\sigma(A+C, B+C)=\sigma(A, B)$（若 $S_{\lambda}$ 是由 $\|x\|\leqslant\lambda$ 定义的球，注意 $A+S_{\lambda}$ 与 $B+S_{\lambda}$ 都是闭凸集，并用 a)）。

**c)** 由 a) 与 b) 推出：赋范空间 E 的非空紧凸子集所成之集 $\Re(\mathrm{E})$，赋以距离 $\sigma$ 后，可以等同于一个赋范空间中的一个锥，该空间的合成法则在 $\Re(\mathrm{E})$ 上诱导出法则 $(\mathrm{A}, \mathrm{B}) \to \mathrm{A} + \mathrm{B}$ 与 $(\lambda, \mathrm{A}) \to \lambda\mathrm{A}$。

## 解答

**a)** 固定 $a\in A$、$x_1\in X$，从 $a+x_n\in B+X$ 递归选择 $b_n\in B,x_{n+1}\in X$ 使 $a+x_n=b_n+x_{n+1}$。于是
$$
a+(x_1-x_{m+1})/m=\frac1m\sum_{n=1}^m b_n\in B.
$$
紧集 $X-X$ 在拓扑向量空间里有界，故左端趋于 $a$，用 $B$ 闭即得 $a\in B$。因此当 $A,B$ 均为非空闭凸集时，相等 $A+X=B+X$ 可双向消去 $X$。题面若只假设 $A,B$ 是任意非空子集，则后一句是假的，例如在实直线取 $A=\{0,2\},B=\{0,1,2\},X=\{0,1\}$，两和集都是 $\{0,1,2,3\}$。

**b)** $\sigma$ 为 Hausdorff 距离，写 $S_\lambda=\{x:\|x\|\le\lambda\}$。对包含关系 $A\subset B+S_\lambda$、$B\subset A+S_\lambda$ 加上 $C$，保持成立；对所有 $\lambda>\sigma(A,B)$ 取下确界，得 $\sigma(A+C,B+C)\le\sigma(A,B)$。反之，若 $\lambda>\sigma(A+C,B+C)$，则 $A+C\subset(B+S_\lambda)+C$ 和相反包含成立。$B+S_\lambda,A+S_\lambda$ 闭且凸（紧集加闭集闭），由 a) 消去 $C$，得到反向不等式。

**c)** 取差的形式对 $(A,B)$，约定 $(A,B)\sim(A',B')$ 当 $A+B'=A'+B$。由 a) 的可消去性可核对这是等价关系，并使逐坐标 Minkowski 加法成为交换群，以交换两坐标为取负。用正数同时伸缩两坐标作为正标量乘法，负标量再取负，零标量为零元。对凸集有 $sA+tA=(s+t)A$（$s,t\ge0$），这连同交换群法则给出实向量空间的公理。令 $\|[(A,B)]\|=\sigma(A,B)$；b) 使它与代表元无关，且由 $\sigma(A+C,B+D)\le\sigma(A,B)+\sigma(C,D)$、齐次性和距离分离性得范数。$A\mapsto[(A,\{0\})]$ 等距，且其像在加法与非负数倍下封闭，恰诱导所要求的运算。

---
