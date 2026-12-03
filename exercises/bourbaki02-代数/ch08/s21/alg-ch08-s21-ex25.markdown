## 题面

¶ 考虑表示 $\pi_{\mathbf{n}}$（$\mathfrak{S}_n$ 的与 $\mathfrak{S}_n$ 在集合 $\mathbf{n} = [1, n]$ 上的作用相伴的表示）（习题 6）。设 $k$ 是一个正整数，$\chi_k$ 是表示 $\wedge^k \pi_{\mathbf{n}}$ 的特征标。

a) 设 $\sigma \in \mathfrak{S}_n$。证明公式 $\chi_k(\sigma) = \sum \varepsilon (\sigma |S)$，其中求和取遍诸子集 $S$（$\mathbf{n}$ 的具有 $k$ 个元素且满足 $\sigma (S) = S$ 的子集）所成的集合。

b) 证明 $\wedge^{k}\pi_{n}$ 是 $\mathfrak{S}_n$ 的与元素 $(n-k,1,\ldots,1)$（$\mathcal{S}_n$ 的元素）相伴的一个不可约表示（利用弗罗贝尼乌斯公式计算这个表示的特征标，并注意和式

$$
\Delta (\mathbf {X}) f ^ {\boldsymbol {\alpha}} (\mathbf {X}) = \sum_ {\sigma \in \mathfrak {S} _ {n}} \varepsilon (\sigma) X _ {1} ^ {\sigma (n) - 1} \dots X _ {n} ^ {\sigma (1) - 1} f ^ {\boldsymbol {\alpha}} (\mathbf {X})
$$

中 $X^{p'}$ 的系数非零的那些项对应于这样的置换 $\sigma$：对每个 i 满足 $\sigma(i) \leqslant i + 1$，且满足 $\sigma(i) = i$（对 $1 \leqslant i < n - k$）。

## 解答

a) 取由按自然序排列的 $k$ 元子集对应的楔基。置换把这个基向量送到其像子集的基向量再乘限制置换的符号。仅固定子集贡献迹，故有题式。

b) 题面结论应作用于**坐标和为零的标准表示** $W$，而非全置换模。因为置换模为 $K\oplus W$，其 $k$ 次外幂为 $\bigwedge^k W\oplus\bigwedge^{k-1}W$，在 $1\le k<n$ 时两项非零，已经不是单的。

证明修正版。对钩形分拆 $(n-k,1,\ldots,1)$（恰有 $k$ 个 $1$），设第一列的方格为 $c_0,c_1,\ldots,c_k$，$c_0$ 位于第一行。向量 $v=\bigwedge_{i=1}^k(e_{c_i}-e_{c_0})$ 属于 $\bigwedge^k W$，第一列置换在其上作用为符号（这是该列的坐标和零子空间的最高外幂）。故 $b_{\mathbf p}v=(k+1)!v$。行群固定 $c_i$（$i\ge1$），只让 $c_0$ 在第一行移动；$a_{\mathbf p}v$ 的 $e_{c_1}\wedge\cdots\wedge e_{c_k}$ 系数为 $|\mathcal P|\ne0$。因而 $Ac_{\mathbf p}\to\bigwedge^k W,\ x\mapsto xv$ 非零，源不可约。

习题 24(f) 给出钩形表示的维数 $\binom{n-1}k$：令 $r=n-k-1$，递降列 $\mathbf p'$ 从 $\{0,\ldots,n-1\}$ 去掉 $r$、加入 $n+r$ 所得。阶乘及 Vandermonde 比值的变化为
$$
\frac{r!}{(n+r)!}
\frac{\prod_{0\le j<n,\ j\ne r}(n+r-j)}
     {\prod_{0\le j<n,\ j\ne r}|r-j|}
=\frac{1}{n\,r!\,k!}.
$$
乘 $n!$ 给所需维数。这与 $\dim\bigwedge^k W$ 相同，故同构。对非模正特征，习题 23 已给同样的绝对单性；幂等元及秩由正文基变换定理保留，或把特征零计算在 $\mathbf Z[1/n!]$ 上进行后基变换。于是修正版在题设范围内成立。

---
