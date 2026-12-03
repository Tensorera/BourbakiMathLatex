## 题面

\* 设 $p$ 是一个素数，且 $G$ 为一个交换 $p$ -挠群（VII，第 10 页）。

a) 设 $G_i \subset G$ 为满足以下条件的元素 $x \in G$ 的集合：对每个 $l$ ，方程 $p^{l} y = x$ 有一个解。证明 $G_i$ 是 $G$ 的一个直因子。

b) 假设方程 px = 0 在 G 中只有有限多个解。证明：对每个整数 l，核 $_{l}G$ （即 G 中乘以 $p^{l}$ 的核）是一个有限群，并且秩 $r(l)$ （即 $F_{p}$ -向量空间 $_{l}G/_{(l-1)}G$ 的秩）是 l 的递减函数，因此当 $l > l_{0}$ （ $l_{0}$ 足够大）时为常数。（利用初等因子定理（VII，第 24 页）。证明 $G/G_{i}$ 是一个被 $p^{l_{0}}$ 零化的有限群。）

c) 进一步假设 $\mathbf{G} = \mathbf{G}_i$ 。证明映射 $l \mapsto r(l)$ 是常数。记 $\mathbf{H} = (\mathbf{Z}[1/p]/\mathbf{Z})^{(1)}$ ，证明对每个 $l$ 存在同构 $_l\mathbf{G} \to {}_l\mathbf{H}$ ，并且每个同构 $_l\mathbf{G} \to {}_l\mathbf{H}$ 扩展为同构 $(l+1)\mathbf{G} \to {}_{(l+1)}\mathbf{H}$ 。由此推出 $\mathbf{G}$ 同构于 $\mathbf{H}$ .

d) 在 b) 的假设下，证明存在整数 n 和一个映射 $i \to n_i$ （从 $N - \{0\}$ 到 N 中，具有有限支撑），使得 G 同构于 $(\mathbf{Z}[1/p]/\mathbf{Z})^n \oplus \bigoplus_{i} (\mathbf{Z}/p^i \mathbf{Z})^{n_i}$ 。证明整数 n 和映射 $i \mapsto n_i$ 是唯一地

由映射 $l \mapsto \text{Card}(l\mathbf{G})$ 所决定的。\*

## 解答

记 $G[p^\ell]=\{x:p^\ell x=0\}$，并令 $G_i=\bigcap_{\ell\ge0}p^\ell G$。

**a)** 在任意交换 $p$-挠群上，这一断言不成立。令 $G$ 由 $x,y_1,y_2,\ldots$ 生成，关系为 $px=0$、$p^ny_n=x$（$n\ge1$）。向 $\mathbf Z[1/p]/\mathbf Z$ 作映射 $x\mapsto1/p$、$y_n\mapsto1/p^{n+1}$，可见 $x\ne0$。而 $G/\langle x\rangle\simeq\bigoplus_{n\ge1}\mathbf Z/p^n\mathbf Z$，其所有非零元素均有某一个非零坐标，因而不在全部 $p^\ell$ 倍子群中。故 $G_i=\langle x\rangle$。投影到这个循环子群若存在，必杀死 $pG$，却须固定 $x\in pG$，矛盾。以下的有限性假设保证所求分裂。

**b)** 若 $G[p]$ 有限，由 $p:G[p^{\ell+1}]\to G[p^\ell]$ 的核有限，归纳得所有 $G[p^\ell]$ 有限。该映射诱导
$$
G[p^{\ell+1}]/G[p^\ell]\hookrightarrow G[p^\ell]/G[p^{\ell-1}],
$$
故 $r(\ell)$ 单调不增并最终稳定。

对 $x\in G_i$，可对每个 $\ell$ 取 $t_\ell\in p^\ell G$ 使 $pt_\ell=x$。这些原像位于 $G[p]$ 的一个有限陪集中，故某个 $t$ 在无界多个 $\ell$ 上出现，即 $t\in G_i$。所以 $pG_i=G_i$。与 $p$ 互素的整数在任何 $p$-挠群上都诱导自同构，故 $G_i$ 可除。为证分裂，从 $G_i$ 上的恒等映射出发，用 Zorn 引理取定义在子群 $A\subset G$ 上的极大延拓 $f:A\to G_i$。若 $y\notin A$，令 $n$ 为 $y+A$ 的阶。可除性给出 $b\in G_i$ 使 $nb=f(ny)$，于是 $f(a+ky)=f(a)+kb$ 定义良好并给出真延拓，矛盾。故得到投影，写 $G=G_i\oplus R$。

$R$ 中无限高度的元素只有零。若 $R$ 中元素的阶无界，则各有限子群 $(p^\ell R)[p]$ 非零，且递减，公共非零元素将有无限高度，矛盾。故 $R$ 有界，由各 $G[p^\ell]$ 有限可知 $R$ 有限。可除性使 $p:G_i[p^{\ell+1}]\to G_i[p^\ell]$ 满射，核为 $G_i[p]$，所以 $r_{G_i}(\ell)=r_{G_i}(1)$。由 $r_G=r_{G_i}+r_R$，稳定值只能为 $r_{G_i}(1)$。故 $\ell>l_0$ 时 $r_R(\ell)=0$，即 $p^{l_0}R=0$。

**c)** 令 $t=r(1)$，题面 $H$ 的直和重数应为 $t$。若 $G=G_i$，上述满射说明 $r(\ell)=t$，$|G[p^\ell]|=p^{\ell t}$。有限交换群分解表明 $G[p^\ell]$ 有 $t$ 个循环因子且每个阶为 $p^\ell$，因此与 $H[p^\ell]$ 同构。给定同构，取 $G[p^\ell]$ 的循环基 $g_j$，以 $h_j$ 为其像。分别提升为 $g'_j,h'_j$，使 $p g'_j=g_j$、$p h'_j=h_j$。这些提升也是循环基：任一关系乘以 $p$ 后，各系数都是 $p^\ell$ 的倍数，再用 $p^\ell g'_j=p^{\ell-1}g_j$ 的线性无关性可知系数皆为 $p^{\ell+1}$ 的倍数；由基数等式，它们生成全群。映射 $g'_j\mapsto h'_j$ 延拓给定同构。取相容同构之并即可。

**d)** 由 b)、c) 及 $R$ 的有限交换群分解，得到题述形式。此时
$$
r(\ell)=n+\sum_{j\ge\ell}n_j,\qquad
n=\lim_{\ell\to\infty}r(\ell),\qquad n_\ell=r(\ell)-r(\ell+1).
$$
而 $r(\ell)=\log_p(|G[p^\ell]|/|G[p^{\ell-1}]|)$，故这些不变量唯一。

---
