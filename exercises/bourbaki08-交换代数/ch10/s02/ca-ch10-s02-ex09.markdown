## 题面

**第 9 题**

设 A 为 Noether 局部环。

**a)** 设 M 为一个有限生成 Macaulay A-模，N 为 M 的一个包含 $\mathfrak{m}_{A}M$ 的子模。证明 N 是一个 Buchsbaum 模，且有 $i(N) = (\dim(M) - 1)[M/N : \kappa_{A}]$ 。

**b)** 若 A 是 Macaulay 环，则理想 $\mathfrak{m}_{A}$ 是一个 Buchsbaum 模，且当 $\dim(A) \geqslant 2$ 时它不是 Macaulay 的。

**c)** 设 $k$ 为一个域；我们取 A 为 $k[[X,Y]]$ 的由 $X^4, X^3Y, XY^3, Y^4$ 生成的子环。有 $\dim(A) = 2$ ，$\text{prof}(A) = 1$ ，且 A 是一个 Buchsbaum 环，其 $i(A) = 1$ （对 M 取 A 的整闭包并应用 $a$ ）。

## 解答

**a)** 设 $d=\dim M\ge1$，$Q=M/N$ 被 $\mathfrak m$ 杀掉且有限长度，所以非零的 $N$ 与 $M$ 维数相同；在非极大支撑点两者局部化相同，故它们的部分参数组相同。一组部分参数对 Macaulay 模 $M$ 正则。对 $0\to N\to M\to Q\to0$ 用该组的 Koszul 同调，得到正次的 $H_j(N)\simeq H_{j+1}(Q)$，故被 $\mathfrak m$ 杀掉。追加最后一项的映射锥长列把对应的 $H_1(N)$ 映满末项乘法核，因此 $N$ 弱正则，继而 Buchsbaum。

对长度 $d$ 的参数组，零阶同调段为
$$
0\to Q^d\to N/\mathfrak qN\to M/\mathfrak qM\to Q\to0.
$$
$Q$ 维数零，故 $e_\mathfrak q(M)=e_\mathfrak q(N)$；$M$ Macaulay 使该重数等于 $\ell(M/\mathfrak qM)$。取长度即得 $(d-1)\ell Q$。维数零的模自动 Buchsbaum，其 $i$ 为零，题中公式应限 $d\ge1$。

**b)** 取 $M=A,\ N=\mathfrak m$，得到 $i(\mathfrak m)=d-1$。$d\ge2$ 时该数正，而 Macaulay 模的参数正则给 $i=0$，故 $\mathfrak m$ 不为 Macaulay。零环或零理想的例外可按零模处理。

**c)** 取完备子环（若采用多项式子环，则在齐次极大理想局部化）。令 $B$ 为总次数被四整除的幂级数组成的第四 Veronese 环。次数四的单项式只缺 $X^2Y^2$；两个次数四允许指数集 $\{0,1,3,4\}$ 相加给所有 $0,\ldots,8$，然后归纳得到所有总次数至少八的四倍数单项式。故 $B/A=k\overline{X^2Y^2}$，且 $\mathfrak m_AB\subset A$。$B$ 是 $k[[X^4,Y^4]]$ 上秩四自由模（按两指数模四的余数分解），所以作为有限 $A$-模维数及深度都为二。$B$ 也是正规化，因为 $X^2Y^2=(X^3Y)^2/X^4$ 在 $\operatorname{Frac}A$ 内，$B$ 有限于 $A$，而 $\operatorname{Frac}B\cap k[[X,Y]]=B$（乘一个非零零级分母，按总次数模四的分块检验），后一个幂级数环整闭。用 a) 得 $i(A)=1$ 且 $A$ Buchsbaum；深度引理作用于 $0\to A\to B\to k\to0$ 给 $\operatorname{prof}A=1$。

---
