## 题面

**第 24 题** ¶

第 6 节的约定除非另有说明均有效。

设 K 为任意特征 p 的域。~我们再次采用定义 1。

**(a)** 证明除非 $p = n = 2$，$\mathfrak{gl}(n, \mathbf{K})$ 的仅有的非平凡理想

是 1 维中心 $\mathfrak{z}$（以 $\sum_{i=1}^{n} E_{ii}$ 为基）以及由迹为 0 的矩阵组成的李代数 $\mathfrak{sl}(n, \mathrm{K})$。（除所指出的例外情形外，注意若理想 $\mathfrak{a}$ 包含某个 $E_{ij}$，则它必然包含 $\mathfrak{sl}(n, \mathrm{K})$。若 $\mathfrak{a}$ 包含一个不属于 $\mathfrak{b}$ 的元素，则用至多四个适当选取的元素 $E_{ij}$ 去乘该元素，即得到某个 $E_{ij}$ 的非零倍数。）若 $n$ 不是 $p$ 的倍数，证明 $\mathfrak{gl}(n, \mathrm{K})$ 是 $\mathfrak{z}$ 与 $\mathfrak{sl}(n, \mathrm{K})$ 的直和，且 $\mathfrak{sl}(n, \mathrm{K})$ 单。反之，若 $n$ 是 $p$ 的倍数且 $n > 2$，证明 $\mathfrak{sl}(n, \mathrm{K}) / \mathfrak{z}$ 单（同样的方法）。

**(b)** 证明当 $n$ 是 $p$ 的倍数且 $n > 2$ 时，$\mathfrak{gl}(n, \mathbf{K}) / \mathfrak{sl}(n, \mathbf{K})$ 的根基为 $\{0\}$，但它有交换的商 $\mathfrak{gl}(n, \mathbf{K}) / \mathfrak{sl}(n, \mathbf{K})$。

## 解答

令 $S=\mathfrak{sl}(n,K)$，$Z=KI$。以下 $n\ge2$；若 $n=1$，则 $\mathfrak{gl}(1,K)=Z$ 为一维交换代数，$S=0$。

**(a)** 先证明 $S$ 的任一含有非标量矩阵的理想（以及 $\mathfrak{gl}(n,K)$ 的这类理想）都包含某个 $E_{ij}$，其中 $i\ne j$。若所取矩阵 $A=(a_{ij})$ 对角且非标量，与适当 $E_{ij}$ 取括号即可。若 $a_{ji}\ne0$ 且特征非二，使用
$$
[E_{ij},[E_{ij},A]]=-2a_{ji}E_{ij}.
$$
在特征二且 $n\ge3$ 时，取三个不同指标 $i,j,k$，有
$$
[E_{ij},[E_{ik},A]]=a_{ji}E_{ik}+a_{ki}E_{ij}.
$$
再与 $E_{jk}$ 取括号，就得到 $a_{ki}$ 乘以 $E_{ik}$（符号在此特征无影响）。可选 $k,i$ 使 $a_{ki}\ne0$。所有用于取括号的矩阵单位都在 $S$ 中。

在 $n=2$、特征非二时，含 $E_{ij}$ 的理想也含 $E_{ii}-E_{jj}$，再括即有 $E_{ji}$。当 $n\ge3$，取 $k\ne i,j$，从 $E_{ij}$ 与 $E_{jk},E_{ki}$ 的括号得到 $E_{ik},E_{kj}$，再依次用 $[E_{kj},E_{ji}]=E_{ki}$、$[E_{jk},E_{ki}]=E_{ji}$ 得反向矩阵单位。再用 $[E_{ab},E_{bc}]=E_{ac}$ 得全部非对角矩阵单位，反向对括得到所有零迹对角矩阵。因此所论理想包含 $S$。

于是 $\mathfrak{gl}(n,K)$ 中的非零真理想只有标量线 $Z$ 与余维一的 $S$。若 $n\ne0$ 于 $K$，则 $S\cap Z=0$，由同一论证 $S$ 单且 $\mathfrak{gl}(n,K)=Z\times S$。若 $n=0$ 于 $K$ 且 $n>2$，则 $Z\subseteq S$，同一论证表明 $S/Z$ 无真非零理想，它也非交换，例如 $[E_{12},E_{23}]=E_{13}$ 模 $Z$ 非零，故为单代数。

**(b)** 扫描原文这里要求的是 $\mathfrak{gl}(n,K)/Z$ 的根基为零。由（a），这个商的唯一非零真理想 $S/Z$ 是非交换单代数，所以没有非零可解理想，整个商也因含 $S/Z$ 而不可解。另一方面它有一维交换商 $\mathfrak{gl}(n,K)/S$，由迹给出。题面将前一个商也写成 $\mathfrak{gl}(n,K)/S$，但这个一维代数的根基恰是自身。

---
