## 题面

设 G 是一个群，M 是一个不一定交换的群（赋予一个同态 $\varphi: G \to \text{Aut}(M)$）；对 $g \in G$ 与 $m \in M$，令 $^{g}m = \varphi(g)(m)$。用 $H^{0}(G, M)$ 表示 M 中被 G 的作用固定的元素所成的子群；它的单位元素称为 $H^{0}(G, M)$ 的标记元素或特异元素。设 $Z^{1}(G, M)$ 是映射 $c: G \to M$ 所成之集，其中 c 满足 $c(gh) = c(g)^{g}c(h)$（对 G 中的 g, h）。对 $c \in Z^{1}(G, M)$ 与 $m \in M$，映射 $g \mapsto mc(g)(^g m)^{-1}$ 属于 $Z^{1}(G, M)$；这就定义了群 M 在 $Z^{1}(G, M)$ 上的一个作用。商集记作 $H^{1}(G, M)$；它带有一个标记元素，即取值 1 的常值映射的类。若 M 是交换的，则集合 $H^{1}(G, M)$ 与习题 1 中定义的那个重合。

a) 设 N 是另一个赋予 G 的作用的群，并设 $u: M \to N$ 是一个与 G 的作用相容的群同态。对 i = 0, 1，定义同态 $\mathrm{H}^{i}(u): \mathrm{H}^{i}(\mathrm{G}, \mathrm{M}) \to \mathrm{H}^{i}(\mathrm{G}, \mathrm{N})$，它们把 $\mathrm{H}^{i}(\mathrm{G}, \mathrm{M})$ 的标记元素映为 $\mathrm{H}^{i}(\mathrm{G}, \mathrm{N})$ 的标记元素。

b) 设 $0 \to M' \xrightarrow{\iota} M \xrightarrow{\pi} M'' \to 0$ 是带 G 中算子的群的一个正合列。设 $x'' \in \mathrm{H}^0(\mathrm{G}, \mathrm{M}'')$，并设 x 是 M 的一个元素，使得 $\pi(x) = x''$。证明存在一个元素 $c' \in \mathrm{Z}^1(\mathrm{G}, \mathrm{M}')$，使得 $\iota \circ c'(g) = g^{-1}c(g)$（对每个 $g \in G$），并且 $c'$ 在 $\mathrm{H}^1(\mathrm{G}, \mathrm{M}')$ 中的类只依赖于 $x''$；我们把该类记作 $\partial(x'')$。证明序列

$$
0 \to \mathrm{H} ^ {0} (\mathrm{G}, \mathrm{M} ^ {\prime}) \xrightarrow {\mathrm{H} ^ {0} (\iota)} \mathrm{H} ^ {0} (\mathrm{G}, \mathrm{M}) \xrightarrow {\mathrm{H} ^ {0} (\pi)} \mathrm{H} ^ {0} (\mathrm{G}, \mathrm{M} ^ {\prime \prime}) \xrightarrow {\partial}
$$

$$
\mathrm{H} ^ {1} (\mathrm{G}, \mathrm{M} ^ {\prime}) \xrightarrow {\mathrm{H} ^ {1} (\iota)} \mathrm{H} ^ {1} (\mathrm{G}, \mathrm{M}) \xrightarrow {\mathrm{H} ^ {1} (\pi)} \mathrm{H} ^ {1} (\mathrm{G}, \mathrm{M} ^ {\prime \prime})
$$

是正合的（映射序列 $G \xrightarrow{i} F \xrightarrow{p} E$（其中集合 E 带有一个标记元素 e）称为在 F 处正合，如果 $\operatorname{Im}(i) = p^{-1}(e)$）。

c) 此外，假设 $M'$ 包含在 M 的中心内。构造一个映射 $\partial^{1}: H^{1}(G, M'') \to H^{2}(G, M')$，使得单位元素在 $\partial^{1}$ 下的逆像是 $H^{1}(\pi)$ 的像。再定义群 $H^{1}(G, M')$ 在集合 $H^{1}(G, M)$ 上的一个作用，使得两个元素在这个作用下共轭当且仅当它们在 $H^{1}(\pi)$ 下有相同的像。

d) 设 K 是一个交换域，L 是 K 的一个有限伽罗瓦扩张（伽罗瓦群为 G），n 是一个整数。让 G 作用在群 $\mathbf{GL}_{n}(\mathrm{L})$ 上，其作法是令 $\sigma A = (\sigma(a_{ij}))$（对 $\sigma \in G$ 与 $A = (a_{ij}) \in \mathbf{GL}_{n}(\mathrm{L})$）。由 V, §10, No. 5, 第 64 页，命题 9 推出，集合 $\mathrm{H}^{1}(\mathrm{G}, \mathbf{GL}_{n}(\mathrm{L}))$ 只含一个元素（“希尔伯特定理 90”）。

## 解答

以 $g\cdot x$ 表示作用。闭链满足 $c(gh)=c(g)(g\cdot c(h))$。代入可验 $m\cdot c$ 仍是闭链且定义作用；系数交换时其轨道正是相差边界的各类。

a) 零次取 $u$ 在不变量上的限制，一次取 $[c]\mapsto[u\circ c]$。相容性保证保闭链和等价关系，且保标记点。非交换一次同调只需是带基点集合。

b) 连接公式应为 $\iota(c'(g))=x^{-1}(g\cdot x)$。它落在核中，直接相乘得闭链条件。换提升为 $xm'$，闭链变成由 $(m')^{-1}$ 作用所得，故连接良定义。前两步是取不变量的左正合性。在 $H^0(M'')$ 处，连接为基点恰可再乘核中元素将提升变成不变元。在 $H^1(M')$ 处，若闭链在 $M$ 中等价于平凡闭链，就写为 $x^{-1}(g\cdot x)$，其 $\pi(x)$ 不变，故来自连接。若 $M$ 中闭链投影到 $M''$ 后等价于平凡的，提升给出该等价的零次元素并调整，得到取值于 $M'$ 的闭链。各反向包含由构造直接成立。

c) 提升一次闭链 $c''$ 到一族 $a_g\in M$，令 $b(g,h)=a_g(g\cdot a_h)a_{gh}^{-1}\in M'$。$M'$ 中心性使结合律给出交换的二次闭链等式；改变提升则乘一个边界。若改变 $c''$ 的代表，用代表该等价的元素的提升同时调整 $a_g$，中心性使 $b$ 不变。故 $[b]$ 良定义，且为零恰能调整出一次闭链提升。$H^1(G,M')$ 通过逐点相乘作用于 $H^1(G,M)$。同一轨道显然同像；若两个类同像，先提升代表该等价的元素来调整其中一个使投影闭链逐点相同，两者比值即为 $M'$ 中一次闭链。

d) 用闭链 $c$ 定义 $L^n$ 上的半线性作用 $v\mapsto c(\sigma)\sigma(v)$。Galois 下降给出不变向量的 $L$-基，令列为该基的矩阵为 $P$。于是 $c(\sigma)\sigma(P)=P$，即 $c(\sigma)=P\sigma(P)^{-1}$，与平凡类等价。

---
