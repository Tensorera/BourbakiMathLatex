## 题面

**第 1 题**

设 A 为一个环，p 为 A[T] 的齐次素理想，且 $p_{0}$ 为 A 中的素理想 $p \cap A$。

**a)** 若 $T \in p$，则 $p = p_{0} + T \cdot A[T]$。

**b)** 若 T $\notin$ p，则 $\mathfrak{p} = \mathfrak{p}_0$。A[T]。

**c)** 推出在情形 $a)$ 下有 $\operatorname{htgr}(\mathfrak{p}) = \operatorname{ht}(\mathfrak{p}_0) + 1$，而在情形 $b)$ 下有 $\operatorname{htgr}(\mathfrak{p}) = \operatorname{ht}(\mathfrak{p}_0)$。

**d)** 证明 $\dim \operatorname{gr}(\mathbf{A}[\mathbf{T}]) = \dim (\mathbf{A}) + 1$。

**e)** 由此推出一个满足 dim(B) ≠ dimgr(B) 的分次环 B 的例子（p.84, 习题 7）。

## 解答

**a)、b)** 每个齐次元形为 $aT^n$。若 $T\in\mathfrak p$，所有正次齐次元都在 $\mathfrak p$，只需常数项落入 $\mathfrak p_0$，得 a)。若 $T\notin\mathfrak p$，素性说明 $aT^n\in\mathfrak p$ 当且仅当 $a\in\mathfrak p_0$，得 b)。

**c)** 同类型的素理想间的链就是 $A$ 中的素链。异类型可以从不含 $T$ 切换到含 $T$，且至多一次，切换时收缩允许相等。故不含 $T$ 的素点的分次高度等于收缩的高度；含 $T$ 时至多多一步，而且把收缩链扩张为不含 $T$ 的同型链，再添 $\mathfrak p_0+(T)$，确能多一步。

**d)** 对 c) 取上确界得 $\dim_{\rm gr} A[T]=\dim A+1$。

**e)** 取 $K=k(u)$，其中 $u$ 超越于 $k$，及 $A=k+tK[[t]]$。$A$ 是局部整环，极大理想 $\mathfrak m=tK[[t]]$，每个非零素理想均为 $\mathfrak m$：若其中有 $0\ne a\in\mathfrak m$，则对任意 $b\in\mathfrak m$，$b^N/a$ 在充分大的 $N$ 时属于 $\mathfrak m$，故 $b\in\sqrt{(a)}$。于是 $\dim A=1$。但在 $B=A[T]$ 中，求值 $T\mapsto u$ 到 $K((t))$ 的素核 $\mathfrak P$ 非零（含 $tT-tu$）。若某多项式在 $u$ 处为零，模 $t$ 后它成为在超越元 $u$ 处为零的 $k$-多项式，所有系数必在 $\mathfrak m$，故 $\mathfrak P\subset \mathfrak m B$。又 $t\notin\mathfrak P$。得到严格链 $(0)\subsetneq \mathfrak P\subsetneq\mathfrak mB\subsetneq(\mathfrak m,T)$，故 $\dim B\ge3$，而 $\dim_{\rm gr}B=2$。

---
