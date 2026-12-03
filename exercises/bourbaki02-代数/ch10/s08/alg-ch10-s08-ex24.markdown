## 题面

我们用 dhf(A)（相应地，dif(A)、tdf(A)）表示使该维数有限的 A-模的投射（相应地，内射、平坦）维数的上确界。若 A 具有有限同调维数，则 dhf(A) = dif(A) = dh(A) 且 tdf(A) = td(A)。若 td(A) &lt; ∞，我们有 tdf(A) = td(A)。 a) 证明 tdf(A) ≤ dif(A°)；若 A 是左诺特的，则等号成立（利用 X，第 189 页，习题 3）。

b) 假设 A 是左诺特的。证明我们有 dhf(A) ≤ di\_A(A\_s)。若 di\_A(A\_s) 与 dif(A) 都是有限的，证明它们相等（利用第 202 页习题 2）。

c) 设 G 是一个不等于单位元的有限群，并设 A 为环 $\mathbf{Z}^{(G)}$ 。证明我们有

$$
\mathrm{dh} (\mathbf {A}) = + \infty , \mathrm{dhf} (\mathbf {A}) = \mathrm{dif} (\mathbf {A}) = \mathrm{tdf} (\mathbf {A}) = 1, \mathrm{di} _ {\mathbf {A}} (\mathbf {A} _ {s}) = + \infty
$$

（参见第 193 页习题 20）。

d) 假设环 A 是自内射的（参见 X，第 171 页，习题 26），且不是半单的。证明每个非投射 A-模都有无限投射维数和无限内射维数。由此推出 dh(A) = +∞，dhf(A) = dif(A) = tdf(A) = di\_A(A\_s) = 0。

## 解答

若全局投射维数有限，所有投射、内射、平坦维数均有限。习题 4、6 表明全局内射维数等于全局投射维数，习题 8 表明所有左模平坦维数的上确界为 tor 维数。后一结论也给出 $\operatorname{td}(A)<\infty$ 时的 $\operatorname{tdf}(A)=\operatorname{td}(A)$。

**a)** 写 $L^+=\operatorname{Hom}_{\mathbb Z}(L,\mathbb Q/\mathbb Z)$。对左模 $L$ 和右模 $N$，由投射分解与张量–Hom 伴随有
$$
\operatorname{Ext}_{A^\circ}^i(N,L^+)\simeq
\operatorname{Tor}_i^A(N,L)^+.
$$
$\mathbb Q/\mathbb Z$ 是内射余生成元，故 $\operatorname{di}_{A^\circ}L^+=\operatorname{dpl}_A L$，得到不等式。如果 $A$ **右**诺特，可对循环右模 $N$ 取逐项有限秩自由的分解，得到另一同构
$$
\operatorname{Ext}_{A^\circ}^i(N,T)^+\simeq
\operatorname{Tor}_i^A(N,T^+)
$$
对任意右模 $T$ 成立。循环模检测两种维数，故 $\operatorname{di}_{A^\circ}T=\operatorname{dpl}_A T^+$，从而得等号。印本仅假定左诺特时，等号不成立：习题 20 的 $B$ 左诺特，有 $\operatorname{tdf}(B)=1$ 而 $\operatorname{dif}(B^\circ)=2$。

**b)** 设 $d=\operatorname{di}_A A<\infty$，否则第一不等式直接成立。按习题 5(b)，任意自由模及其投射直和项的内射维数至多 $d$。若 $\operatorname{dp}_A M=n>0$，取最短投射分解，其最左端投射模 $P_n$ 给出 $\operatorname{Ext}_A^n(M,P_n)\ne0$：$P_n$ 的恒等映射若是余边缘，则最左端嵌入分裂，分解可缩短。因此 $n\le d$。若有有限内射维数为 $m>d$ 的模 $N$，取短正合列 $0\to K\to F\to N\to0$，其中 $F$ 自由。Ext 长正合列给出 $\operatorname{di}K=m+1$，因为高于 $d$ 次时 $\operatorname{Ext}_A^i(-,N)\simeq\operatorname{Ext}_A^{i+1}(-,K)$。迭代可得任意大的有限内射维数。因此当 $\operatorname{dif}(A)$ 有限时，所有有限内射维数都至多 $d$。正则模取得 $d$，故相等。

**c)** 这里印本最后一个值应为 $1$。令 $A=\mathbb Z[G]$。取单位元系数的函数 $\lambda:A\to\mathbb Z$，则 $a\mapsto(b\mapsto\lambda(ba))$ 是 $A\simeq\operatorname{Hom}_{\mathbb Z}(A,\mathbb Z)$ 的左模同构，因为群元素与其逆元给出对偶基。将长 $1$ 的 $\mathbb Z$-内射分解施以 $\operatorname{Hom}_{\mathbb Z}(A,-)$，得到长 $1$ 的 $A$-内射分解，因 $A$ 在 $\mathbb Z$ 上自由且余诱导保持内射。任取素数 $p$，从 $A\xrightarrow{p}A$ 的短分解得 $\operatorname{Ext}_A^1(A/pA,A)=A/pA\ne0$，故 $\operatorname{di}_A A=1$。

$A$ 两侧诺特，因它在中心 $\mathbb Z$ 上有限生成。任意内射 $A$-模 $E$ 都是 $\operatorname{Hom}_{\mathbb Z}(A,E)$ 的直和项：自然嵌入由 $x\mapsto(a\mapsto ax)$ 给出，利用 $E$ 内射可分裂。后者由相同的对偶基同构于 $A\otimes_{\mathbb Z} E$，在 $A$ 上投射维数至多 $1$。所以有限内射分解中的各内射项投射维数至多 $1$，从最右端开始，对每个短正合列用 Ext 得到被分解模的投射维数也至多 $1$。各投射模内射维数至多 $1$，再沿投射分解可知有限投射维数的模内射维数至多 $1$。因此 $\operatorname{dif}(A)=1$，由 b) 得 $\operatorname{dhf}(A)\le1$，而 $A/pA$ 取得该值。由 a) 及 $g\mapsto g^{-1}$ 给出的反同构，有 $\operatorname{tdf}(A)=1$。最后，$G$ 含一个非平凡素数阶循环子群，限制标量保存投射性；习题 28(d) 给出 $\operatorname{dp}_A\mathbb Z=\infty$，故 $\operatorname{dh}(A)=\infty$。

**d)** 题目所引的第 171 页采用自内射环的等价条件，即投射模恰是内射模（且该环两侧诺特和阿廷）。故有限投射分解可从左端用内射性逐级分裂，有限内射分解可从右端用投射性逐级分裂。若 $A$ 非半单，必有非投射模，因此全局维数无限，同时 $\operatorname{dhf}(A)=\operatorname{dif}(A)=\operatorname{di}_A A=0$。反环也自内射，故 a) 给出 $\operatorname{tdf}(A)=0$。

---
