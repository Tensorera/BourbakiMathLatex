## 题面

**第 1 题** ¶

设 A 是环，p 是 A 的素理想，B 是有限生成 A-代数，并设 $r_{1} \subset \cdots \subset r_{m}$ 是 B 的位于 p 之上的非空递增理想序列。证明存在元素 $a \in A - p$ 与 B 的元素的一个有限族 $(y_{k})_{1 \leqslant k \leqslant q}$，具有下列性质：

**(1)** 若记 $\mathbf{B}' = \mathbf{A}[y_1, \ldots, y_q]$，且 $\mathbf{S}$ 是 $a$ 的幂所成之集，则环 $\mathbf{S}^{-1}\mathbf{B}$ 在 $\mathbf{S}^{-1}\mathbf{B}'$ 上整。

**(2)** 对每个 $i$（$1 \leqslant i \leqslant m$），存在整数 $h(i) \geqslant 0$，使得 $\mathfrak{r}_i$ 包含 $y_1, \ldots, y_{h(i)}$，且对每个多项式 $\mathbf{P} \in \mathbf{A}[\mathbf{X}_{h(i)+1}, \ldots, \mathbf{X}_q]$，关系 $\mathrm{P}(y_{h(i)+1}, \ldots, y_q) \in \mathfrak{r}_i$ 蕴涵 $\mathbf{P}$ 的所有系数都属于 $\mathfrak{p}$。

此时理想 $\mathfrak{r}_i\cap \mathbf{B}'$ 由 $\mathfrak{p}$ 与诸 $y_{k}$（其中 $k\leqslant h(i)$）生成。（对 $m$ 用归纳法，从而化归为 $m = 1$ 的情形。然后设 $\mathfrak{r} = \mathfrak{r}_1\alpha$；对 A-代数 B 的生成元个数 $n$ 用归纳法。设 $(x_{i})_{1\leqslant i\leqslant n}$ 是这样一个生成系，$\mathfrak{s}$ 是 $\mathrm{A}[\mathrm{X}_1,\dots ,\mathrm{X}_n]$ 中由满足 $\mathrm{P}(x_1,\ldots ,x_n)\in \mathfrak{r}$ 的那些 P 组成的理想；则 $\mathfrak{s}\supset \mathfrak{pA}[\mathrm{X}_1,\ldots ,\mathrm{X}_n]$；按 $\mathfrak{s}$ 是否等于 $\mathfrak{pA}[\mathrm{X}_1,\ldots ,\mathrm{X}_n]$ 区分两种情形。在第二种情形，存在多项式 $\mathrm{Q}\in \mathrm{A}[\mathrm{X}_1,\ldots ,\mathrm{X}_n]$，它的所有系数都不在 $\mathfrak{p}$ 中，且它属于 $\mathfrak{s}$。证明可以确定整数 $m_i$（$2\leqslant i\leqslant n$），使得当记 $x_1' = \mathrm{Q}(x_1,\ldots ,x_n),x_i' = x_i - x_1^{m_i}$（$2\leqslant i\leqslant n$）时，存在元素 $b\in \mathrm{A} - \mathfrak{p}$，使 $bx_{1}$ 在 $\mathrm{C} = \mathrm{A}[x_2',\ldots ,x_n']$ 上整；把归纳假设应用于 A-代数

$$
\mathrm{B} _ {1} = \mathrm{A} [ x _ {2} ^ {\prime}, \dots , x _ {n} ^ {\prime} ]
$$

以及理想 $\mathfrak{r} \cap \mathbf{B}_1$。）

## 解答

令 $x_1,\ldots,x_n$ 生成 $B$。以下按 $n$ 归纳，允许链中有相等的理想。归纳同时保持一个性质：所得 $y$ 可给为 $x$ 的 $n$ 个多项式，且把这些多项式的系数模 $\mathfrak p$ 并把输入视为独立未定元时，它们代数无关。对于 $n=0$ 显然。若全部 $\mathfrak r_i$ 对于 $x$ 的多项式关系都只有系数在 $\mathfrak p$ 中的那些，便取 $y=x$、$a=1$、$h(i)=0$。

否则令 $j$ 为第一处有额外关系的指标。可取 $Q\in A[X_1,\ldots,X_n]$，使 $Q(x)\in\mathfrak r_j$，且每个非零系数均不在 $\mathfrak p$ 内（删去其余项仍是关系）。$Q$ 不是常数，因为 $\mathfrak r_j\cap A=\mathfrak p$。选足够在各变量间拉开次数的正整数权 $(1,m_2,\ldots,m_n)$，使 $Q$ 的不同单项式的加权次数互异。置
$$
w=Q(x),\qquad x_i'=x_i-x_1^{m_i}\quad(2\le i\le n),\qquad C=A[x_i':i\ge2].
$$
将 $X_i=X'_i+X_1^{m_i}$ 代入 $Q$，在 $X_1$ 的最高次数项只有一个原单项式贡献，故最高系数是某个 $b\in A\setminus\mathfrak p$。因而 $x_1$ 在 $(C[w])_b$ 上整，其他 $x_i=x_i'+x_1^{m_i}$ 也在其上整。题面提示的整性基环这里应含 $w=x_1'$：换元后的方程右侧是 $w$。例如 $B=A[X_1]$、$\mathfrak p=0$、$\mathfrak r=(X_1)$ 时，不能要求 $bx_1$ 整于 $A$。

对子代数 $C$ 及尾链 $(\mathfrak r_i\cap C)_{i\ge j}$ 使用归纳，得到 $n-1$ 个元 $y'_1,\ldots,y'_{n-1}$ 和局部化所需的 $a'\notin\mathfrak p$。取 $a=ba'$，并取 $(y_1,\ldots,y_n)=(w,y'_1,\ldots,y'_{n-1})$。由整性的传递性，$B_a$ 整于 $A[y]_a$。对 $i\ge j$，有 $w\in\mathfrak r_i$，故 (2) 由归纳成立，只需在原截点上加 $1$。对 $i<j$，$x$ 的像在 $B/\mathfrak r_i$ 中代数无关。此时 $(x'_2,\ldots,x'_n,x_1)$ 是它们的多项式可逆换元；$w$ 对 $x_1$ 具有正次数且最高系数模 $\mathfrak p$ 非零，所以 $w$ 与 $x'_i$ 代数无关。归纳的附带性质保证各 $y'_k$ 是 $x'_i$ 中代数无关的多项式，故 $w$ 与全体 $y'_k$ 仍代数无关。这也验证了归纳的附带性质，且给出对 $i<j$ 取 $h(i)=0$ 的结论。

最后，若 $P(y)\in\mathfrak r_i$，先将前 $h(i)$ 个变量置零。余下多项式的各系数由 (2) 都在 $\mathfrak p$ 中，而所舍各项都在 $(y_1,\ldots,y_{h(i)}) B'$ 中，故 $\mathfrak r_i\cap B'=\mathfrak p B'+(y_1,\ldots,y_{h(i)})B'$。

---
