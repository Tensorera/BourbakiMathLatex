## 题面

假设存在（含幺）$k$ -代数的一个同态 $\pi: \mathbf{A} \to k$ ，它赋予 $k$ 一个 A-模结构。我们考虑标准分解 $\mathbf{B}(\mathbf{A}, k)$ （X，第 58 页）；对于 $n \geqslant 0$ ，我们把 $\mathbf{B}_n(\mathbf{A}, k)$ 与 $\mathbf{A} \otimes_k \mathbf{A}^{\otimes^n}$ 等同起来，并用 $a[a_1, ..., a_n]$ 表示 $a \otimes a_1 \otimes \cdots \otimes a_n$ ，即 $\mathbf{A} \otimes_k \mathbf{A}^{\otimes^n}$ 中的元素。

a) 证明复形 $\mathbf{B}(\mathbf{A}, k) \otimes_k \mathbf{B}(\mathbf{A}, k)$ 定义了 $(\mathbf{A} \otimes_k \mathbf{A})$ -模 $k$ 的一个分解。证明同态 $(\mathbf{A} \otimes_k \mathbf{A})$ -线性

$$
g: \mathbf {B} (\mathbf {A} \otimes_ {k} \mathbf {A}, k) \rightarrow \mathbf {B} (\mathbf {A}, k) \otimes_ {k} \mathbf {B} (\mathbf {A}, k)
$$

使得

$$
g \left(\left[ x _ {1} \otimes y _ {1}, \dots , x _ {n} \otimes y _ {n} \right]\right) = \sum_ {0 \leqslant p \leqslant n} \pi \left(x _ {p + 1} \dots x _ {n}\right) \left[ x _ {1}, \dots , x _ {p} \right] \otimes y _ {1} \dots y _ {p} \left[ y _ {p + 1}, \dots , y _ {n} \right]
$$

当 $x_{1},\ldots,x_{n},y_{1},\ldots,y_{n}$ 属于 A 时，是分解的一个态射。

b) 假设A是交换的。证明在B(A, k)上存在一个分次A-代数的结构，使得对于 $x_{1}, \ldots, x_{n} \in A$ :

$$
\left[ x _ {1}, \dots , x _ {p} \right] \left[ x _ {p + 1}, \dots , x _ {n} \right] = \sum_ {\sigma \in M _ {p, n}} \varepsilon (\sigma) \left[ x _ {\sigma (1)}, \dots , x _ {\sigma (n)} \right]
$$

其中 $M_{p,n}$ 是 $S_{n}$ 中由这样的置换 $\sigma$ 所构成的子集： $\sigma(1) < \cdots < \sigma(p)$ 与 $\sigma(p + 1) < \cdots < \sigma(n)$ 。

证明B(A, k)于是成为一个微分分次A-代数（X，第183页，练习18）。

## 解答

**(a)** 增广标准复形 $B(A,k)\to k$ 有 $k$-线性收缩，将 $a[a_1,\ldots,a_n]$ 送到 $1[a,a_1,\ldots,a_n]$。标准微分的首面消去插入的 $1$，其余各面与先微分后插入的项逐项变号抵消。故两份标准复形张量后仍经增广同伦等价于 $k\otimes_k k$，得到 $A\otimes_k A$-模 $k$ 的正合分解。

把 $B_n(A\otimes_k A,k)$ 看作两个标准单纯模的逐次张量。在题给映射的第 $p$ 项，第一因子取顶点 $0,\ldots,p$ 的前面，第二因子取顶点 $p,\ldots,n$ 的后面。前面以增广消去后缀，后面把前缀乘进首系数，恰为题列公式。对全微分验算：删去严格位于 $p$ 之前或之后的顶点，对应先取该面再在剩余顶点分割，符号相同。第一因子删末顶点的项与其前一分割中第二因子删首顶点的项相同而符号相反。故所有项与先微分再应用该映射的各项一致。零次的映射与增广相容。

**(b)** 若 $\sigma$ 如题以 $\sigma(1)<\cdots<\sigma(p)$ 及 $\sigma(p+1)<\cdots<\sigma(n)$ 定义，则它给出每个字母在合并后的位置，字中应排成 $[x_{\sigma^{-1}(1)},\ldots,x_{\sigma^{-1}(n)}]$。按题面用 $\sigma$ 本身时，乘积并不结合。例如在 $\mathbb Q[a,b,c]$ 的标准复形中，按原式展开，$([a][b])[c]$ 与 $[a]([b][c])$ 里 $[c,a,b]$ 的系数分别为 $0$、$2$。

用上述修正，每项是保留两个字内部次序的合并，系数为合并排列的符号。两种括号中的合并都与保留三个字内部次序的合并一一对应，且符号在两步合并下相乘，所以乘法结合，空字为单位。交换两个长度为 $p,q$ 的字把符号乘以 $(-1)^{pq}$。在微分中，来自两个不同字的相邻字母的合并项，配以交换这两个字母后的合并，所得项相同而符号相反。来自同一字的相邻字母的合并项则等同于先在该字取面再合并。计数在被合并位置前的异字字母，合并排列的符号变化抵消相应面符号变化；若在第二个字取面，还出现横过第一个字的因子 $(-1)^p$。删首位并乘进首系数、删末位并施增广的两端面同样按该位置来自哪个字归类，给出相同的 Leibniz 符号。由此 $d(uv)=d(u)v+(-1)^p u\,d(v)$，得到微分分次代数。

---
