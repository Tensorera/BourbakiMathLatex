## 题面

**第 4 题**

设 E 是一个复向量空间，$\mathbf{T}_{q}^{p}(\mathrm{E})$ 是 E 上 $(p,q)$ 型张量组成的空间（《代数》第 III 章，§5，节 6）。用 $\mathrm{H}_{q}^{p}(\mathrm{E})$ 表示 $\mathbf{T}_{q}^{p}(\mathrm{E})$ 中由对称张量（即属于 $\mathbf{T}\mathbf{S}^{p}(\mathrm{E})\otimes\mathbf{T}\mathbf{S}^{q}(\mathrm{E}^{*})$ 在 $\mathrm{T}_{q}^{p}(\mathrm{E})$ 中的像、且被收缩 $c_{j}^{i}$（对 $i\in\{1,p\}$ 与 $j\in\{p+1,p+q\}$）零化的那些张量）组成的子空间（同上）。

**a)** 证明 $\mathrm{H}_{q}^{p}(\mathbf{C}^{n})$ 在 $\mathbf{GL}(n,\mathbf{C})$ 下稳定，从而在 $\mathbf{SU}(n,\mathbf{C})$ 下稳定；把 $\mathbf{SU}(n,\mathbf{C})$ 的这个表示记作 $\tau_{q}^{p}$。

**b)** 证明 $\tau_q^p$ 是一个不可约表示，其最高权（用 §4 习题 1 的记号）是 $p\varpi_1 + q\varpi_{n - 1}$。

**c)** $\mathbf{SU}(3,\mathbf{C})$ 的每个不可约表示都同构于诸表示 $\tau_q^p$ 之一。

$d$ ) 设 $(x_{i})_{1\leq i\leq n}$ 是 $\mathbf{C}^n$ 的典则基，$(y_{j})_{1\leq j\leq n}$ 是对偶基。证明 $\mathrm{H}_q^p (\mathbf{C}^n)$ 可与由多项式 $\mathrm{P}\in \mathbf{C}[x_1,\ldots ,x_n,y_1,\ldots ,y_n]$（次数为 $p$，关于诸 $x_{i}$；次数为 $q$，关于诸 $y_{i}$；且满足 $\sum_{i = 1}^{n}\frac{\partial^2\mathrm{P}}{\partial x_i\partial y_i} = 0$）组成的空间等同。

## 解答

**a)** 对称化和自然配对下的收缩都是 $\operatorname{GL}(E)$-等变，所以其所给共同核稳定。

**d)** 用对称张量与双齐次多项式的识别，所有单指标收缩在对称化后只差一个非零常数，统一对应 $\Delta=\sum_i\partial_{x_i}\partial_{y_i}$。这给所求模型（$p=0$ 或 $q=0$ 时没有收缩）。

**b)** 取 $n\ge2$。令 $L=\sum_i x_i y_i$，则 $[\Delta,L]=n+D_x+D_y$。这个交换式作用在 $L^j h$ 上给
$\Delta L^j h=j(n+a+b+j-1)L^{j-1}h$，其中 $h$ 为双次数 $(a,b)$ 的调和多项式。对较小双次数归纳，即知 $\Delta:S^pE\otimes S^qE^*\to S^{p-1}E\otimes S^{q-1}E^*$ 满射（一个次数为零时目标为零）。最高向量 $x_1^p y_n^q$ 位于核，权为 $p\varpi_1+q\varpi_{n-1}$。Weyl 维数为
$$
\binom{n+p-2}{p}\binom{n+q-2}{q}\frac{p+q+n-1}{n-1},
$$
与 $\dim(S^pE)\dim(S^qE^*)-\dim(S^{p-1}E)\dim(S^{q-1}E^*)$ 相同（$n=2$ 时为 $p+q+1$）。故该最高权单模已占整个核。

**c)** $\mathrm{SU}_3$ 的所有占优整权正好是 $p\varpi_1+q\varpi_2$，由最高权分类得结论。

---
