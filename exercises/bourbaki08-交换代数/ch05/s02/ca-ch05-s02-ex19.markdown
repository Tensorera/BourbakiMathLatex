## 题面

**第 19 题** ¶

设 A 是整闭整环，K 是它的分式域，K' 是 K 的次数为 n 的有限代数扩张，A' 是 K' 中包含 A 的子环，它在 A 上整且以 K' 为分式域；若 p 是 A 的素理想，用 $\mathbf{A}_{\mathfrak{p}}^{\prime}$ 表示 $\mathbf{A}^{\prime}$ 的分母属于 $\mathbf{A}-\mathfrak{p},\mathfrak{p}$ 的分式环；则称 p 在 $\mathbf{A}^{\prime}$ 中非分歧，如果 $\mathfrak{p}\mathbf{A}_{\mathfrak{p}}$ 在 $\mathbf{A}_{\mathfrak{p}}^{\prime}$ 中非分歧。

**(a)** 设 $\mathfrak{p}_i^{\prime}(1\leqslant i\leqslant r)$ 是 $\mathbf{A}'$ 的位于 $\mathfrak{p}$ 之上的诸素理想。设 $d_{i}$ 是 $\mathbf{A}' / \mathfrak{p}_i'$ 的分式域在

A/p 的分式域上的次数的可分部分；证明 $\sum_{i=1}^{r} d_i \leqslant n$。（化归为习题 18。）

**(b)** 下列条件等价：

（α）理想 p 在 A' 中非分歧。

（β）A' 包含 K' 在 K 上的一组基，其判别式属于 A - p。

$(\gamma)\sum_{i=1}^{r}d_{i}=n.$

特别地，若 $r = n$，则 $\mathfrak{p}$ 在 $\mathbf{A}'$ 中非分歧。

给出一个例子，其中 $p$ 在 $A'$ 中非分歧，但 $A'$ 不是有限生成 $A$ -模（参见习题 9 (a)）。

**(c)** 若 A 的每个素理想都在 A' 中非分歧，则称 A 在 A'（或在 K'）中非分歧。证明此时 A' 是忠实平坦 A-模（参见第二章 § 3 第 4 节命题 15 的推论）。设 K” 是 K' 的次数为 n' 的有限代数扩张；设 A' 是 A 在 K' 中的整闭包，A” 是 A 在 K” 中的整闭包；为使 A 在 A” 中非分歧，必须且只需 A 在 A' 中非分歧且 A' 在 A” 中非分歧。

**(d)** 设 $k$ 是域，$A$ 是整闭的整 $k$ -代数，$K$ 是它的分式域。设 $k'$ 是 $k$ 的有限可分代数扩张，次数为 $n$（在 $k$ 上）。证明：若 $k' \otimes_k K$ 是域，则 $A$ 在 $k' \otimes_k K$ 中非分歧（考虑本原元 $x$（$k'$ 在 $k$ 上的）以及 $k' \otimes_k K$ 的由诸 $x^i$（$0 \leqslant i \leqslant n - 1$）组成的基）。

## 解答

**(a)** 局部化 $A$ 于 $A\setminus\mathfrak p$，用 $A'_{\mathfrak p}$ 作其整扩张。其极大理想对应于位于 $\mathfrak p$ 上的 $\mathfrak p_i'$，其剩余域恰为 $\operatorname{Frac}(A'/\mathfrak p_i')$（该商倒置 $A/\mathfrak p$ 的非零元后为整于域的整环，故为域）。基环的剩余域为 $\operatorname{Frac}(A/\mathfrak p)$。因此习题 18 的上界给出 $\sum_i d_i\le n$。

**(b)** $(\alpha)\Leftrightarrow(\gamma)$ 是习题 18 在这个局部化上的结论。若 $(\alpha)$ 成立，取 $A'_{\mathfrak p}$ 中单位判别式的 $K$ 基，用一个 $A\setminus\mathfrak p$ 的公共分母相乘，使基全部落入 $A'$。此操作只把判别式乘上一个在 $A_{\mathfrak p}$ 中可逆的因子。所得判别式由整性及 $A$ 整闭属于 $A$，在 $A_{\mathfrak p}$ 中可逆即不在 $\mathfrak p$ 中，故有 $(\beta)$。反之将 $(\beta)$ 的基直接局部化即得 $(\alpha)$。若 $r=n$，各 $d_i\ge1$，配合上界必全为 $1$，给出非分歧。

取习题 9 的特征非二例，用其中的 $v_i,y_i$。$A$ 整闭（整闭整环在有限群下的不变量环整闭），而 $A'$ 不是有限 $A$-模。取 $\mathfrak p=(v_0)A'\cap A$；$y_0^2$ 和 $4$ 均不在 $\mathfrak p$ 中。$1,y_0$ 是 $K'/K$ 的一组基，判别式为 $4y_0^2\notin\mathfrak p$，故此非零素理想在 $A'$ 中非分歧。

**(c)** 若每个 $\mathfrak p$ 非分歧，习题 18 (a) 给出 $(A')_{\mathfrak p}$ 为秩 $n$ 的自由 $A_{\mathfrak p}$-模，因此 $A'$ 平坦，且每一剩余纤维非零，故忠实平坦。

对塔式扩张，固定 $\mathfrak p$，令 $\mathfrak p_i'$ 为上方素理想，$\mathfrak p_{ij}''$ 为 $\mathfrak p_i'$ 上方的素理想。以 $d_i$、$e_{ij}$ 分别记两级剩余域的可分次数。可分次数在域塔中相乘，故顶层可分次数之和为
$$
\sum_i d_i\sum_j e_{ij}\le n'\sum_i d_i\le n'n .
$$
两个不等式均由 (a)。因 $d_i>0$，链等号当且仅当 $\sum_i d_i=n$ 且每个 $\sum_j e_{ij}=n'$。由 (b)，这等价于 $\mathfrak p$ 在 $A'$ 非分歧且每个 $\mathfrak p_i'$ 在 $A''$ 非分歧。对所有 $\mathfrak p$ 应用即可。

**(d)** 取 $k'/k$ 的本原元 $x$。假设张量积是域，其维数为 $n$，$1,x,\ldots,x^{n-1}$ 仍是基，且这些元在 $A$ 上整。基的判别式是常数域扩张的非零判别式在 $A$ 中的像，为 $k^\times$ 中的元，故是 $A$ 的单位。由 (b) 每个素理想非分歧。

---
