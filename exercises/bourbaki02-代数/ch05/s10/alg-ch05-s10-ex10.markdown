## 题面

设 $\mathbf{K}$ 是一个完全域，使得对于每个整数 $n > 1$ 存在一个伽罗瓦扩张 $\mathbf{N}$ （ $\mathbf{K}$ 的）使得 $\operatorname{Gal}(\mathbf{N} / \mathbf{K})$ 同构于交错群 $\mathfrak{A}_n$ ；例如，对于每个特征为 0 的域 $k$ ，域 $\mathbf{K} = k(\mathbf{X}_n)_{n \in \mathbb{N}}$ （无穷多个未定元上的有理分式域）具有此性质（V，第 59 页，例 5）。

a) 设 A 为一个由 > 1 的整数组成的有限集，且设 $\Omega$ 为 K 的一个代数闭包。一个元素 $x \in \Omega$ 称为 A-可构造的，如果存在 K 的扩张组成的一个递增序列 $K = E_{0} \subset E_{1} \subset \cdots \subset E_{r} \subset \Omega$ ，使得每个次数 $[E_{j}: E_{j-1}]$ （对于 $1 \leqslant j \leqslant r$ ）都属于 A，且 $x \in E_{r}$ 。证明存在一个极大元 L ，于子扩张 $E \subset \Omega$ （其中每个 $x \in E$ 是 A-可构造的）所成的集合中。对于每个 $x \notin L$ 证明次数 $[L(x): L]$ 属于 N - A。

b) 设 $a$ 是 $\mathbf{A}$ 的最大元，并且令 $n$ 为一个满足 $n \geqslant \max (a + 1,5)$ 的整数。证明存在一个扩张 $\mathbf{M}$ （ $\mathbf{L}$ 的）使得 $[\mathbf{M}:\mathbf{L}] = n$ 。（首先观察到，存在一个不可约多项式 $f \in \mathbf{K}[\mathbf{K}]$ ，其次数为 $n$ ，使得如果 $\mathbf{N}$ 是 $f$ 的分裂域， $\operatorname{Gal}(\mathbf{N} / \mathbf{K})$ 同构于 $\mathfrak{A}_n$ ；设 $y \in \Omega$ 为 $f$ 在 $\Omega$ 中的一个根并且令 $E = K(y)$ 。证明我们必然有 $E \cap L = K$ ，因此 $L(E)$ 是所要求的域。用反证法论证，注意到 $E \cap L$ 的元素是 A-可构造的，并且关系 $E \cap L \neq K$ 将蕴含一个正规子群 $\Gamma$ （ $\mathfrak{A}_n$ 的，满足 $1 < (\mathfrak{A}_n:\Gamma) < n$ ）的存在性，这将与 $\mathfrak{A}_n$ 的单性相矛盾（I，第 143 页，习题 16）。

## 解答

**(a)** 令 $\mathcal T$ 为从 $K$ 出发、每级次数都在 $A$ 中的有限塔顶端的域。按定义，可构造元素就是 $\bigcup_{T\in\mathcal T}T$ 中的元素。由 Zorn 引理，所有元素可构造的子域有极大者 $L$，因为链并仍满足条件。

需要一个有限逼近性质。对任意有限 Galois 子域 $N/K$，存在 $T\in\mathcal T$ 使 $T\cap N=L\cap N$，且 $T$ 可同时包含 $L$ 的任给有限子集。事实上 $N$ 的中间域只有有限多个。对每个严格包含 $L\cap N$ 的中间域 $J\subseteq N$，$LJ$ 严格大于 $L$，故由极大性可选一个 $z_J\in LJ$ 不可构造。将这些元素写成关于 $L$ 中有限多个系数及 $J$ 中元素的有理式。把这些系数、任给有限子集以及 $L\cap N$ 的生成元合在一起，生成 $L$ 的一个有限子域。因 $K$ 完全，此子域有单个原始元，而原始元属于 $L$，所以在某个 $T\in\mathcal T$ 中。若此时 $T\cap N$ 严格大于 $L\cap N$，把该交取作 $J$，便会有 $z_J\in T$，矛盾。

若 $x\notin L$、$[L(x):L]=d\in A$，对任意 $y\in L(x)$，取一个有限 Galois 子域 $N/K$，包含 $x$、其在 $L$ 上极小式的系数以及用于表达 $y$ 的 $L$ 中系数。极小式在 $L\cap N$ 上依然不可约，故 $[(L\cap N)(x):L\cap N]=d$。取上述 $T$，由 $N/K$ Galois，$NT/T$ 的自同构群限制到 $N$ 后正是 $\operatorname{Gal}(N/(T\cap N))$，故 $[T(x):T]=d$。将这一级接到构造塔上，得到 $y$ 可构造。于是 $L(x)$ 的所有元素都可构造，违反极大性。

**(b)** 取 $\operatorname{Gal}(N/K)=A_n$ 的扩张。$A_n$ 的点稳定子指数为 $n$，其固定域写为 $E=K(y)$，由原始元定理可选 $y$。相应的作用忠实，所以 $y$ 的极小多项式的分裂域正是 $N$。对 $n\ge5$，$A_n$ 没有指数在 $2,\ldots,n-1$ 的子群。否则其陪集作用非平凡，由单性而忠实，但 $|A_n|=n!/2>(n-1)!$，不可能。

从 $N\cap K=K$ 出发，沿任何 $T\in\mathcal T$ 的塔逐级归纳。若 $N\cap T_i=K$，则 $NT_i/T_i$ 的群仍为 $A_n$。其与下一层 $T_{i+1}$ 相交得到的子域次数至多为 $[T_{i+1}:T_i]\le a<n$，故只能为 $T_i$。于是 $N\cap T_{i+1}=K$。因此 $N$ 中的可构造元素都在 $K$，尤其 $N\cap L=K$。$NL/L$ 的群仍为 $A_n$，对点稳定子取固定域得到 $LE$，其次数为 $n$。

---
