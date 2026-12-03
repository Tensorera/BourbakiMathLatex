## 题面

¶ 设 G 是一个群，M 是一个 Z[G]-模。让 G 作用在 C $^{1}$ (G,M) 上，其作法是把 $(g,f)\in\mathrm{G}\times\mathrm{C}^{1}(\mathrm{G},\mathrm{M})$ 映为 G 上的函数 $h\mapsto gf(g^{-1}h)$。回顾（I, §6, 第 149 页，习题 8），M 上的一个 G-平均是一个 Z[G]-线性映射 $\mu:C^{1}(\mathrm{G},\mathrm{M})\to\mathrm{M}$，它满足 $\mu(c_{x})=x$，其中 $c_{x}$ 表示取值 $x\in\mathrm{M}$ 的常值函数。

a) 证明若 M 容许一个 G-平均，则 $\mathrm{H}^{n}(\mathrm{G},\mathrm{M})$ 为零（对 $n \geqslant 1$）。（对 $q \geqslant 1$，设 $h^{q}: \mathrm{C}^{q}(\mathrm{G},\mathrm{M}) \to \mathrm{C}^{q-1}(\mathrm{G},\mathrm{M})$ 是如下同态：对 G 中的 $g_{1}, \ldots, g_{q-1}$ 与 $c \in \mathrm{C}^{q}(\mathrm{G}, \mathrm{M})$，把 $h^{q}(c)(g_{1}, \ldots, g_{q-1})$ 定义为 $\mu$ 作用于函数 $g \mapsto c(g_{1}, \ldots, g_{q-1}, (g_{1} \cdots g_{q-1})^{-1}g)$ 所得的像。证明等式 $h^{q+1} \circ d^{q} + d^{q-1} \circ h^{q} = 1_{\mathrm{C}^{q}(\mathrm{G}, \mathrm{M})}$。

b) 设 A 是一个交换群；用 $\mathcal{F}(\mathrm{G},\mathrm{A})$ 表示从 G 到 A 的映射所成的群（赋予由 ${}^{g}f(h)=f(hg)$（对 G 中的 g, h 与 $\mathcal{F}(\mathrm{G},\mathrm{A})$ 中的 f）定义的 G 的作用）。对从 G 到 $\mathcal{F}(\mathrm{G},\mathrm{A})$ 的任何映射 c，用 $\mu(c)$ 表示从 G 到 A 的映射 $g\mapsto c(g^{-1})(g)$。证明 $\mu$ 是 $\mathcal{F}(\mathrm{G},\mathrm{A})$ 上的一个 G-平均；因此我们有 $\mathrm{H}^{q}(\mathrm{G},\mathcal{F}(\mathrm{G},\mathrm{A}))=0$（对 $q\geqslant1$）。

c) 设 $j: M \to \mathcal{F}(G, M)$ 是把 M 的元素 m 映为函数 $g \mapsto gm$ 的映射，并设 $M'$ 是它的余核。证明 j 是单射且是 Z[G]-线性的。由此推出同态 $\partial^{q}: H^{q}(G, M') \to H^{q+1}(G, M)$ 是双射（对 $q \geqslant 1$）。

d) 设 L 是交换域 K 的一个有限伽罗瓦扩张，并设 G 是它的伽罗瓦群。由 b) 与正规基定理（V, §10, No. 9, 第 73 页）推出，群 $\mathrm{H}^{n}(\mathrm{G},\mathrm{L})$ 为零（对 $n \geqslant 1$）。

## 解答

a) 在习题 1 的齐次模型中定义
$$
(h^qF)(x_0,\ldots,x_{q-1})=(-1)^q\mu(z\mapsto F(x_0,\ldots,x_{q-1},z)).
$$
等变性来自平均的 $G$-线性。计算 $h^{q+1}d+dh^q$ 时，删除原坐标的项成对抵消；删除新增坐标的项为对常值函数取平均，给出 $F$。在非齐次模型中这恰为题给公式乘 $(-1)^q$，题面漏了这个符号。故正次数上同调为零。

b) $\mu(kc)(g)=c(k^{-1}g^{-1})(gk)=\mu(c)(gk)$，而 $\mu$ 对常值上链还原其值，因此为平均，应用 a)。

c) $(jm)(1)=m$，而 $(k\cdot jm)(g)=(jm)(gk)=g(km)$，故 $j$ 线性且单射。中间模由 b) 在正次数无上同调，故长正合列给出连接同构。

d) 正规基定理把 $L$ 的加法 $G$-模识别为 $\mathcal F(G,K)$：以 $g^{-1}a$ 为正规基，左乘作用对应于坐标函数的右平移。由 b) 得结论。

---
