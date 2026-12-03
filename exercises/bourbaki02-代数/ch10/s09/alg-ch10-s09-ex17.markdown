## 题面

¶ 设 A 是一个环，使得 A-模 $A_{s}$ 具有有限内射维数（X，第 202 页，习题 4；正则局部环（习题 12）满足此性质）。

a) 设 x 是 A 的一个非零因子且不可逆的元素。证明有

$$
\mathrm{di} _ {\mathbf {A} / \mathbf {A} x} (\mathbf {A} / \mathbf {A} x) = \mathrm{di} _ {\mathbf {A}} (\mathbf {A}) - 1.
$$

（设 0 → A → I⁰ → I¹ → … 是 A 的一个极小内射分解（X，第 182 页，习题 13）；证明复形 Homₐ(A/AX, I¹) → Homₐ(A/AX, I²) → … 定义了 (A/AX)-模 A/AX 的一个极小内射分解。）

b) 我们此后假设环 A 是局部诺特的。证明等式 di(A) = prof(A)（习题 11；对 di(A) 归纳推理）。

c) 设 $(x_{1},\ldots ,x_{n})$ 是 A 的一个完全切割序列，包含在 A 的极大理想中，且 $n = \mathrm{di}(\mathbf{A})$ 。证明环 A 是自内射的（X，第 171 页，习题 26）。

## 解答

**(a)** 任取 $B=A/(x)$。由于 $0\to A\xrightarrow{x}A\to B\to0$ 是自由分解，有 $\operatorname{Ext}_A^1(B,A)=B$，其余次数的 $\operatorname{Ext}_A^i(B,A)$ 为零。取 $A$ 的极小内射分解 $I^\bullet$。$J^i=\operatorname{Hom}_A(B,I^i)$ 是 $B$-内射模，因为 $\operatorname{Hom}_B(N,J^i)=\operatorname{Hom}_A(N,I^i)$ 对任意 $B$-模 $N$ 成立。又 $J^0=0$：若 $I^0$ 中有非零被 $x$ 消去的元素，它张成的非零子模会与本质子模 $A$ 相交，违背 $x$ 在 $A$ 上单射。因此 $J^1\to J^2\to\cdots$ 是 $B$ 的内射分解。极小性保留，因为 $I^i$ 中微分核是本质子模，故它与 $J^i$ 的交仍在 $J^i$ 中本质。特别地，对任意 $B$-模 $N$ 有
$$
\operatorname{Ext}_B^i(N,B)\simeq\operatorname{Ext}_A^{i+1}(N,A).
$$
这总给出 $\mathrm{di}_B B\le \mathrm{di}_A A-1$。

原题未假设局部时，等号一般不成立。例如取 $A=k[[t]]\times k[[u,v]]$，$x=(t,1)$。两分量的内射维数分别为 $1,2$（可用下文 (b) 及各自的参数正则序列），所以 $\mathrm{di}_A A=2$，而 $A/(x)=k$ 的内射维数为零。下面证明等号在 (b) 所用的诺特局部情形成立。

**(b)** 设 $A$ 诺特局部，$d=\mathrm{di}_A A$ 有限。若 $d>0$，由 Baer 判据及移维，存在理想 $I$ 使 $\operatorname{Ext}_A^d(A/I,A)\ne0$。取 $A/I$ 的素理想滤过并用长正合列，得到某个 $\mathfrak p$ 使 $\operatorname{Ext}_A^d(A/\mathfrak p,A)\ne0$。若 $\mathfrak p\ne\mathfrak m$，取 $y\in\mathfrak m\setminus\mathfrak p$。由 $A/\mathfrak p$ 上乘 $y$ 的短正合列和 $\operatorname{Ext}_A^{d+1}(-,A)=0$，乘 $y$ 在有限模 $\operatorname{Ext}_A^d(A/\mathfrak p,A)$ 上满射，违背 Nakayama 引理。故 $\operatorname{Ext}_A^d(k,A)\ne0$。于是局部情形中，对任一正则 $x\in\mathfrak m$，(a) 的 Ext 同构取 $N=k,i=d-1$ 给出相反不等式，故确有 $\mathrm{di}_{A/(x)}(A/(x))=d-1$。

若 $d>0$ 而 $\operatorname{prof}(A)=0$，习题 11(a) 给出 $k\hookrightarrow A$。对该嵌入的短正合列取 $\operatorname{Ext}_A(-,A)$，由 $\operatorname{Ext}_A^d(A,A)=0$ 和次数 $d+1$ 的消失，得到 $\operatorname{Ext}_A^d(k,A)=0$，矛盾。所以 $d>0$ 时可取 $x\in\mathfrak m$ 正则；由 (a) 的局部等式、习题 11(c) 和归纳得 $\operatorname{prof}(A)=d$。若 $d=0$，则不可能有极大理想中的正则元，因为它会使 $\operatorname{Ext}_A^1(A/(x),A)=A/(x)\ne0$；故深度为零。

**(c)** 应为商环 $A/(x_1,\ldots,x_n)$ 自内射。完全切割序列在此诺特局部情形是正则序列，所以逐项用 (a) 的局部等式，商环的内射维数为 $n-n=0$。题面的 $A$ 本身在 $n>0$ 时不能自内射；例如 $A=k[[t]]$、$x_1=t$，内射维数为一，商环 $k$ 自内射。

---
