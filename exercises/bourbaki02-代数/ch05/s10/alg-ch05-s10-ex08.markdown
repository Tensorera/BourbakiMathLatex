## 题面

设 K 是一个域，N 是 K 的有限 n 次伽罗瓦扩张。

a) 设 $p$ 为一个整除 $n$ 的素数，并令 $p^r$ 为 $p$ 的整除 $n$ 的最高幂。证明存在子扩张 $L_i$ （属于 $N$ ， $0 \leqslant i \leqslant r$ ）使得对于 $0 \leqslant i \leqslant r - 1$ , $L_i$ 包含 $L_{i+1}$ , $L_0 = N$ , $L_i$ 是次数为 $p$ 的 $L_{i+1}$ 的伽罗瓦扩张，且 $[L_r: K]$ 不能被 $p$ 整除（参见 I，第 77 页，定理 1 及 I，第 78 页，定理 2）。

b) 设 $x \in \mathbf{N}$ 使得 $\mathbf{N}$ 由 $x$ 及其共轭元生成。证明存在一个子扩张 $\mathbf{E}$ （属于 $\mathbf{N}$ ）使得 $x \notin \mathbf{E}$ 且 $[\mathbf{N} : \mathbf{E}] = p'$ 。（考虑 Sylow $p$ -群 $\mathrm{H}_j$ （属于 $\operatorname{Gal}(\mathbf{N} / \mathbf{K})$ ）以及由它们的并生成的（正规）子群 $\mathbf{H}$ ；若 $F_j$ （相应地 $\mathbf{F}$ ）是 $\mathrm{H}_j$ （相应地 $\mathbf{H}$ ) 的不变子域，证明 $x \notin \mathbf{F}$ 并由此推出存在一个指标 $j$ 使得 $x \notin F_j$ ；然后我们可以取 $E = F_{j}$ 。) 得出结论：存在一个子扩张 $L$ （属于 $\mathbf{N}$ ）使得 $L(x)$ 是次数为 $p$ 的 $L$ 的伽罗瓦扩张（利用 I，第 77 页，命题 12）。

c) 反过来，设 $\Omega$ 为 $N$ 的一个代数闭包，并假设存在一个子扩张 $L$ （属于 $\Omega$ ）使得 $L(x)$ 是次数为 $p$ 的、关于 $L$ 的伽罗瓦扩张。证明此时 $p$ 整除 $n$ 。（观察到 $N \cap L(x) = (N \cap L)(x)$ 且 $(N \cap L)(x)$ 是次数为 $p$ 的 $N \cap L$ 的伽罗瓦扩张.)

## 解答

**(a)** 取阶为 $p^r$ 的 Sylow $p$ 子群 $P$。有限 $p$ 群有一条由 $1$ 到 $P$ 的正规于下一项的链，每个相继指数为 $p$：取中心中的 $p$ 阶子群，再在商中归纳。取不动域，包含方向反过来，并给出每一级的 $p$ 次 Galois 扩张。末域 $N^P$ 对 $K$ 的次数为 $n/p^r$。

**(b)** 若 $x$ 为所有 Sylow $p$ 子群所固定，它便为这些子群生成的正规群所固定。因其正规，$x$ 的每个共轭元也被固定，从而固定整个 $N$，矛盾。故选一个 Sylow 子群 $P$ 不固定 $x$。取 $E=N^P$，则 $[N:E]=p^r$，题面的 $p'$ 按上文读作此数。令 $S$ 为 $P$ 中 $x$ 的稳定子，取 $P$ 内一个极小的严格包含 $S$ 的子群 $Q$。于是 $S$ 是 $Q$ 的极大子群。有限 $p$ 群的极大子群正规且指数 $p$，所以取 $L=N^Q$ 则 $L(x)=N^S$ 是 $L$ 的 $p$ 次 Galois 扩张。

**(c)** $NL/L$ 有限 Galois，其群通过限制嵌入 $\operatorname{Gal}(N/K)$，故 $[NL:L]$ 整除 $n$。$L(x)\subseteq NL$ 给出 $p=[L(x):L]\mid[NL:L]$，于是 $p\mid n$。若要验证题中提示，限制的像固定域为 $N\cap L$，固定 $x$ 的子群的对应固定域为 $N\cap L(x)$，也正是 $(N\cap L)(x)$。

---
