## 题面

设 $X$ 是一个 Hausdorff 拓扑空间。对每个偶 $(K, U)$（由一个紧集 $K$ 与一个开集 $U$——$X$ 中的——组成），设 $I(K, U)$ 是子集 $M \subset X$（满足 $K \subset M \subset U$）所成之集，并设 $\mathcal{T}$ 是由 $\mathfrak{P}(X)$ 的诸子集 $I(K, U)$ 在 $\mathfrak{P}(X)$ 上生成的拓扑。

**a)** 试证：每个集 I(K, U) 在 $\mathfrak{P}(X)$ 中既开又闭；由此推出，$\mathfrak{P}(X)$ 赋以拓扑 $\mathcal{T}$ 后是一个完全正则且全不连通的空间。

**b)** 要使映射 $M \mapsto CM$（从 $\mathfrak{P}(X)$ 到其自身）连续（关于拓扑 T），必须且只须 X 是紧的。

**c)** 取 X 为 R 的区间 [0,1]。试证：映射 $(M,N)\mapsto M\cup N$ 与 $(M,N)\mapsto M\cap N$（从 $\mathfrak{P}(X)\times\mathfrak{P}(X)$ 到 $\mathfrak{P}(X)$ 中）关于拓扑 T 不连续。

**d)** 假设 X 是局部紧的。试证：T 在 X 的紧子集所成之集上诱导的拓扑，细于按 GT, II, §1 习题 5 的程序由 X 上一个一致结构导出的拓扑；除非 X 是离散空间，这两个拓扑不可能相同。

## 解答

**a)** 这些 $I(K,U)$ 对有限交封闭，因而是基（允许空集）。若 $M\notin I(K,U)$，要么有 $x\in K\setminus M$，此时邻域 $I(\varnothing,X\setminus\{x\})$ 含 $M$ 且避开 $I(K,U)$；要么有 $x\in M\setminus U$，此时用 $I(\{x\},X)$。故每个基集开闭。不同的集合由某点的成员关系用这两种开闭集分离，故该拓扑 Hausdorff。开闭基给出点与闭集的连续函数分离，也表明每个连通分支为单点。所以完全正则且全不连通。

**b)** 若 $X$ 紧，取补把 $I(K,U)$ 变为 $I(X\setminus U,X\setminus K)$，因为前一新参数紧、后一新参数开，故连续。反过来，单点族 $\{\varnothing\}=I(\varnothing,\varnothing)$ 开。取补连续便使 $\{X\}$ 开，故存在基邻域 $I(K,X)\subset\{X\}$。但 $K$ 本身属于该基邻域，所以 $K=X$，即 $X$ 紧。

**c)** 取 $M=\mathbb Q\cap[0,1]$、$N=[0,1]\setminus M$。其并为 $X$，而 $\{X\}$ 是开集。任给 $M,N$ 的基本邻域 $I(K,U),I(L,V)$，它们分别包含 $K,L$；因 $K\subset M,L\subset N$ 且 $M,N$ 不交，$K\cup L=X$ 会迫使 $K=M,L=N$，但两集合均非紧。故并映射在 $(M,N)$ 不连续。由 b) 取补是同胚，并与交由 De Morgan 律互相转化，交映射也不连续。

**d)** 对相容一致结构的对称围域 $V$，紧集 $K$ 的相应超空间邻域以同时满足 $L\subset V(K)$、$K\subset V(L)$ 的 $L$ 为基。可将 $V$ 缩为开对称围域 $W$，则 $I(K,W(K))$ 限制到紧集族后，是包含 $K$ 的 $\mathcal T$ 邻域，并满足这两个包含关系（因为 $K\subset L\subset W(K)$）。所以 $\mathcal T$ 更细。

若 $x$ 非孤立，取 $x_i\ne x$ 而 $x_i\to x$ 的网，则 $\{x_i\}\to\{x\}$ 于一致结构所诱导的超空间，却从不属于 $\mathcal T$ 的邻域 $I(\{x\},X)$。故两拓扑不同。若 $X$ 离散，紧集皆有限，于 $\mathcal T$ 中由 $I(K,K)$ 隔离。另一方面对有限 $K$ 可取对称围域 $V$ 使每个 $x\in K$ 都有 $V(x)=\{x\}$（取有限交）；相应的超空间邻域也只含 $K$。因此此时两拓扑均离散且相同。

---
